# Redis Function

A função `gerar_slug` é o único componente da aplicação que não é PHP. Vive em
`docker/redis/encurtador.lua`, corre dentro do servidor Redis, e é ela que decide o
slug, põe o link na fila e escreve a cache — tudo numa execução, sem interrupções.

## Como chega ao servidor

| Peça | Onde |
|---|---|
| O script | `docker/redis/encurtador.lua` — montado no contentor em `/etc/redis/` |
| O arranque | `docker/redis/start.sh`, que o serviço `redis` usa em vez do entrypoint |
| O carregamento | `redis-cli -x FUNCTION LOAD REPLACE < /etc/redis/encurtador.lua` |

O `start.sh` arranca o `redis-server` em segundo plano, espera por `PING` até 30 s
(60 tentativas de meio segundo), e só depois carrega a função. Se o script não
estiver montado, ou se o servidor não responder a tempo, **o contentor morre** em vez
de arrancar sem a função. Um Redis vivo sem `gerar_slug` é pior do que um Redis
caído: o erro aparece no primeiro link criado, em produção.

Duas coisas no carregamento valem a pena:

- o resultado decide-se **pelo texto**, não pelo estado de saída, porque o `redis-cli`
  devolve 0 mesmo quando o servidor responde `ERR`
- a seguir confirma com `FUNCTION LIST` que `gerar_slug` lá está, e volta a matar o
  contentor se não estiver

O `-x` no `redis-cli` é o que passa o script pela entrada padrão em vez de por um
argumento, para o ficheiro ir inteiro em vez de ser partido em palavras.

O `trap` no `TERM` e no `INT` espera pelo servidor antes de sair. Sem essa espera o
contentor morre no `SIGTERM` e o Docker mata o Redis a meio de uma escrita, sem
chegar a fechar o AOF.

`FUNCTION LOAD REPLACE` substitui a definição anterior em vez de falhar por já
existir, o que torna o arranque idempotente — reiniciar o contentor é seguro.

## Porque é uma função e não Lua em `EVAL`

A função é registada sob o nome `gerar_slug`, fica num espaço de nomes próprio e
chama-se por `FCALL`, com o número de chaves declarado:

```
FCALL gerar_slug 2 encurtador:contador encurtador:fila <url> <user_id> <exp> <ttl> <prefixo_cache>
```

Vantagens sobre `EVAL` que o projecto aproveita: o código é transferido uma vez e
fica em cache no servidor, em vez de ir na rede em todas as chamadas; o registo tem
um nome, o que o torna identificável em `redis-cli`; e fica **fora do keyspace** — um
`FLUSHALL` ou um `FLUSHDB` não a apaga, porque não é uma chave.

O preço é a versão 7.0 do Redis. Abaixo disso não há funções, e a alternativa seria
`EVAL` a cada chamada, com o script inteiro na rede.

## O algoritmo

Base 62 sobre o valor do contador, com o alfabeto `0-9A-Za-z`. O número sai em
base 10 do `INCR` e é convertido para base 62 por divisão em Lua, caractere a
caractere — sem `math.pow`, sem precisão a perder pelo caminho.

| Constante | Valor | Razão |
|---|---|---|
| `ALPHABET` | 62 caracteres | Alfabeto sem ambiguidade: maiúsculas e minúsculas são caracteres diferentes, `0` e `O` também |
| `BASE` | 62 | O mesmo alfabeto em número |
| `MIN_ID` | `238328` | O valor a partir do qual a base 62 dá **quatro** caracteres |
| `MAX_LEN` | 10 | O limite: 62¹⁰ ≈ 8,4 × 10¹⁷ slugs |

238328 é 62³. Abaixo dele o slug teria três caracteres, e quatro é o piso do
esquema — o que torna o slug enumerável, e é a razão de `delete()` receber o id em
vez do slug.

### `divmod62()`

Divisão por 62 feita a partir do texto do número, dígito a dígito, mantendo o resto.
A alternativa seria converter a string para número e usar `math.floor` — que perde
exactamente o que interessa, porque o Lua guarda números como doubles de 53 bits e o
contador é para passar disso.

### O `INCR` e o `GET`

A função faz `INCR` e depois **`GET`**, e não usa o valor devolvido pelo `INCR`.
Motivo: o `INCR` devolve um inteiro de 64 bits, mas o Lua converte o retorno para
`double`, e acima de 2⁵³ o `tonumber` já não representa o número inteiro. Ler a
chave com `GET` devolve a representação decimal exacta, que é a que o
`divmod62()` sabe processar. A diferença só aparece quando o contador passa dos 9
quiliões — mas aparece, e um slug duplicado aí é um bug que não se vê.

Se o contador estiver abaixo de `MIN_ID`, é reposto e o slug gerado a partir do piso.

Passado o `MAX_LEN`, a função devolve um erro. É o fim do espaço de endereçamento, e
preferível a um slug truncado.

## A atomicidade

As três operações — `INCR`, `XADD` e `SET` — correm dentro de uma execução de função,
que o Redis não interrompe. Não há `MULTI`/`EXEC` nem lock: é a mesma garantia e sem
o custo.

O que dá:

- **dois links nunca recebem o mesmo slug**, porque o `INCR` é único
- **nunca há slug reservado sem fila**, porque o `INCR` e o `XADD` são a mesma coisa
- **nunca há link na fila sem cache**, porque o `SET` é o passo seguinte

A última é a que produz o efeito visível: o `/r/<slug>` responde imediatamente depois
de o slug ser reservado, muito antes de a linha existir no MySQL.

## A validação está antes do `INCR`

Todas as validações de `ARGV` estão **antes** da primeira escrita, e por uma razão
que não é estética: **o Redis não desfaz as escritas de um script que devolve um
erro.** Um script é atómico, mas atomicidade aqui é só «não há writes intermédios»,
não rollback. Validar depois do `INCR` significaria devolver um erro com o contador
já incrementado — o que para o debugger parece um bug de atomicidade e na verdade
é o comportamento correcto do Redis.

| `ARGV` | Regra | Erro |
|---|---|---|
| `url` | obrigatória, texto | `o link de destino e obrigatorio` |
| `user_id` | texto, `''` se anónimo | `o destino e o utilizador tem de ser texto` |
| `exp` | timestamp Unix ou vazio | `a expiracao tem de ser um timestamp` |
| `ttl` | número, `0` se vazio | `o ttl tem de ser um numero` |
| `prefixo_cache` | obrigatório, texto | `o prefixo da cache e obrigatorio` |

Um `ttl` menor que 1 significa link já expirado, ou expiração no limite. O PHP
decidiu não cachear e a função respeita essa decisão **sem a refazer** — não é ela
que calcula TTL em lado nenhum.

## `KEYS` contra `ARGV`

`KEYS[1]` e `KEYS[2]` são o contador e a fila, e são declarados. A chave da cache
**não** é, e essa é uma excepção deliberada: `link:<slug>` só existe depois de o
slug ser calculado, e o `FCALL` tem de declarar o número de chaves à partida.

Numa instância única não há custo. Sob **Redis Cluster** a chave ficaria por declarar
e a função violaria a regra de que todo o acesso a chaves passa por `KEYS` — daí o
prefixo completo vir em `ARGV`, o que é uma correcção à workaround, não uma
simplificação.

E o prefixo tem de ser o **completo**, com o do phpredis incluído. Dentro do Lua não
há prefixo nenhum — o servidor não sabe nada do cliente. Passar só `link:` faz a
função escrever `link:abc` enquanto o PHP, ao ler, procura
`encurta-link-database-link:abc`: o acerto de cache nunca acontecia, e o bug só se
manifestava em produção, porque o prefixo nunca está vazio. Ver
[`LinkService::cachePrefixCompleto()`](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-02-services).

## O que entra no `STREAM`

O `XADD` escreve três campos, e um quarto **apenas quando há prazo**:

```
url <original> slug <slug> usuario <id|[vazio]>
url <original> slug <slug> usuario <id|[vazio]> exp <timestamp>
```

O `exp` é **omitido** no link sem prazo, e não escrito como texto vazio. A
diferença é o que permite ao consumidor distinguir os dois casos sem adivinhar nem
ter de tratar `""` como nulo. O `usuario` é o inverso: a ausência é o sinal, e por
isso escreve-se `''` e não se omite.

## O que entra na cache

O `SET` escreve o payload com o TTL, e só quando o TTL é maior que zero:

```lua
local destino = {url = link_antigo}
if exp == nil then destino.exp = cjson.null else destino.exp = tonumber(exp) end
redis.call('SET', prefixo_cache .. slug, cjson.encode(destino), 'EX', ttl)
```

O que **não** está no payload é o `id`, e a ausência dele é o dado: a linha ainda não
foi criada. Quem acrescenta o `id` é a leitura ao MySQL, que reescreve a entrada
completa. O tecto de 24 h do link permanente é o que lhe dá hipótese de o fazer —
sem ele, o `{url, exp}` criado aqui nunca seria reescrito e nenhum `Link` chegaria a
sair da cache. Ver `docs/decisoes.md`.

O `exp` viaja como timestamp e não como data legível: o PHP reconstrói com
`CarbonImmutable::createFromTimestamp()`, e um inteiro não tem ambiguidade de fuso.

## Testes

| Ficheiro | Como corre | O que fixa |
|---|---|---|
| `tests/Feature/Redis/RedisFunctionContractTest.php` | Redis à toa | A lista exacta de `ARGV`, pelo nome |
| `tests/Feature/Redis/RedisFunctionIntegrationTest.php` | Redis real | O comportamento, incluindo a chave que o PHP lê a seguir |

O de contrato é o que impede a alguém acrescentar um `ARGV` e esquecer-se de
actualizar o `LinkService`: fixa as posições por nome e falha se a ordem mudar. O de
integração carrega a biblioteca com `FUNCTION LOAD REPLACE` a partir de
`base_path('docker/redis/encurtador.lua')`, e portanto não depende do contentor.

Ver também: [Serviços](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-02-services) · [DTOs](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-03-dtos)

[Voltar ao índice](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)

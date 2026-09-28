# Serviços

`app/Services/` tem um serviço. É a única classe da aplicação que toca no Redis e no
MySQL ao mesmo tempo, e por isso a única que tem de saber a ordem certa de fazer as
duas coisas.

## `App\Services\LinkService`

`final`, sem interface, sem injecção: resolve as dependências pelas facades. Com um
serviço só, uma interface seria um contrato a defender de nada.

### Constantes

| Constante | Valor | Para quê |
|---|---|---|
| `FUNCTION` | `gerar_slug` | A Redis Function chamada por `FCALL` |
| `COUNTER` | `encurtador:contador` | `KEYS[1]` — o `INCR` que dá o número do slug |
| `STREAM` | `encurtador:fila` | `KEYS[2]` — o `XADD` que entrega o link ao consumidor |
| `CACHE_PREFIX` | `link:` | O que vem **depois** do prefixo do phpredis |
| `CACHE_TTL` | `86400` | O tecto de 24 h, em segundos |

### Métodos públicos

| Método | Devolve | O que faz |
|---|---|---|
| `generate(string $originalUrl, ?int $userId = null, ?CarbonInterface $expiresAt = null): string` | `string` | Reserva um slug e põe o link na fila, numa chamada só. Devolve o slug. |
| `listForUser(int $userId, ?string $search = null, int $perPage = 15): LengthAwarePaginator` | paginador de `Link` | Os links de um utilizador, dos mais recentes para os mais antigos, com busca por `slug`. |
| `findBySlug(string $slug): Link\|LinkDTO` | entidade ou DTO | Resolve um slug: cache primeiro, MySQL em caso de falha. |
| `delete(int $linkId): void` | — | Apaga a cache e a linha. |
| `forget(string $slug): void` | — | Invalida só a cache, sem tocar na linha. |

Quatro dos cinco cabem no nome. O que não cabe é `forget()` — e está lá por uma
razão concreta, abaixo.

### `generate()`

Uma chamada `FCALL`, e a função faz as três coisas: `INCR`, `XADD` e `SET`. O que
entra no `ARGV`:

| Posição | Conteúdo | Vazio quando |
|---|---|---|
| 1 | URL original | nunca |
| 2 | `user_id` | link anónimo |
| 3 | `expires_at` como timestamp Unix | link sem prazo |
| 4 | TTL em segundos, já calculado em PHP | nunca — `0` só quando o prazo já passou |
| 5 | **Prefixo completo** da chave de cache | nunca |

O TTL chega pronto. A função Redis não tem relógio próprio em que confiar, e refazer
a regra do tecto em Lua seria tê-la em dois sítios — um dos quais não tem teste PHP.
Ver `docs/decisoes.md`.

O retorno é validado: se não for uma cadeia não vazia, é `RuntimeException`. Uma
função que responde com um valor inesperado não pode passar por um slug.

### `findBySlug()`

Cache primeiro, MySQL depois. E a cache é a fonte de verdade enquanto lá estiver:
uma alteração ao MySQL não aparece até a chave cair, e quem a derruba é `forget()`.

A entrada de cache é JSON com três chaves — `url`, `exp` e `id`:

| `id` presente | O que sai | Porquê |
|---|---|---|
| sim | `Link` | A linha existe; `newFromBuilder()` reidrata-a |
| não | `LinkDTO` | A função escreveu esta entrada na criação e nada mais a tocou |
| `id` inválido (`< 1` ou não inteiro) | `null` | Entrada corrompida |

Uma entrada que não se sabe ler **é apagada**, não ignorada. Sem isso uma chave
corrompida continuaria a falhar até o TTL.

Duas regras de leitura do payload, ambas por causa de uma armadilha do PHP:

- `exp` e `id` são testados com `??` **e** validados com o tipo, porque `??` não
  distingue «a chave não existe» de «o valor é nulo». O `exp` nulo é legítimo e
  significa link permanente; o `id` nulo também.
- o `cjson` do Redis não garante a ordem das chaves, por isso o payload nunca é
  comparado com um literal por igualdade estrita — compara-se campo a campo.

### `ttlFor()`

Toda a regra do TTL cabe nestas cinco linhas:

```php
if ($expiresAt === null) {
    return self::CACHE_TTL;
}

return min(self::CACHE_TTL, $expiresAt->getTimestamp() - now()->getTimestamp());
```

Um link sem prazo recebe o tecto de 24 h. Um link com prazo recebe o que resta até
ele.

O resultado **pode ser negativo**, quando o prazo já passou — e quem chama trata disso
nos dois sítios: `generate()` trava-o em zero com `max($ttl, 0)`, e `writeCache()`
simplesmente não escreve quando dá menos de um segundo. É o que impede que um link já
expirado entre no `SET ... EX -3` e que a cache guarde o que quer que seja.

### `delete()` e `forget()`

`delete()` recebe o **id**, não o slug, e não verifica posse. As duas coisas são
intencionais:

- o id é o que torna a autorização possível à partida, porque o slug é enumerável a
  partir de quatro caracteres
- a verificação em si é do `LinkPolicy`, no exterior — e o `LinkPolicy` ainda não
  existe

`forget()` é o inverso: invalida a cache e não toca na linha. É o que a edição
precisa, senão a alteração só aparece depois do TTL. Existe como método público
para o formato da chave não deixar de viver dentro do serviço e passar a estar
escrito à mão num controller.

### `run()`

Todas as chamadas ao Redis passam por aqui:

```php
$result = $command();

if ($result !== false) {
    return $result;
}

throw new RuntimeException(/* … getLastError() … */);
```

O phpredis 6 devolve `false` em vez de lançar excepção, e `false` é um valor
legítimo para o `GET` de uma chave ausente. Sem esta tradução, uma falha do Redis
passava por «acerto de cache» e o serviço devolvia um link inexistente. Uma falha do
Redis é sempre uma excepção — degrada-se, não se disfarça.

### O que este serviço não faz

Não autoriza nada. Não há `LinkPolicy`, e `delete()` e `listForUser()` pressupõem que
quem chama já verificou a posse. A verificação está decidida em `docs/decisoes.md`;
só não está escrita.

Ver também: [Redis Function](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-05-redis-function) · [DTOs](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-03-dtos) · [Excepções](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-04-exceptions)

[Voltar ao índice](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)

# Serviços

`app/Services/` tem quatro classes. `LinkService` é a fachada usada pelos
controllers; `LinkStreamReader` resolve slugs nas entradas pendentes do stream;
`LinkStreamRemover` remove as entradas de um slug apagado; e
`LinkStreamConsumer` projeta o stream no MySQL. Só o serviço e o consumidor tocam
no Redis e no MySQL ao mesmo tempo.

## `App\Services\LinkService`

`final`, sem interface, com o `LinkStreamReader` e o `LinkStreamRemover`
injectados no construtor. Com um serviço só, uma interface seria um contrato a
defender de nada.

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
| `findBySlug(string $slug): Link\|LinkDTO` | entidade ou DTO | Resolve um slug: cache, stream pendente e MySQL. |
| `delete(int $linkId): void` | — | Escreve o tombstone, remove as entradas do stream e faz soft delete da linha. |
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

Cache primeiro, stream de pendentes depois, MySQL em último recurso. A cache é a
fonte de verdade enquanto lá estiver: uma alteração ao MySQL não aparece até a
chave cair, e quem a derruba é `forget()`.

Se a cache falhar, o `LinkStreamReader` procura o slug nas entradas ainda não
confirmadas do stream. Essa consulta devolve `LinkDTO`, porque a linha ainda pode
não existir. Só quando nem a cache nem o stream resolvem é que a leitura vai ao
MySQL.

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

Além disso, `delete()` garante a remoção nas três fontes: escreve o tombstone
`{"deleted":true}` na cache, pede ao `LinkStreamRemover` para remover as entradas
do slug e faz soft delete da linha. O tombstone é escrito primeiro; se o stream ou
o `UPDATE` falharem, a cache é limpa com `forget()` e o erro propaga. As escritas
normais de cache usam `SET NX`, para não sobrepor o tombstone de uma exclusão
concorrente.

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

## `App\Services\LinkStreamReader`

Procura um slug nas entradas do stream `encurtador:fila` e devolve um `LinkDTO`
com `slug`, `url` e `expiresAt`. Usa o mesmo `LinkStreamEntry::fromFields()` do
consumidor, para que a leitura e a projeção aceitem exactamente o mesmo formato.

O stream é limpo pelo consumidor depois de cada confirmação (`XACK` + `XDEL`), e
o histórico confirmado é removido com `XTRIM`. O `LinkStreamRemover` faz a mesma
limpeza quando um slug é apagado. Por isso o reader só encontra links que ainda
não foram projetados no MySQL. Se a entrada estiver expirada, o `LinkService`
lança `LinkExpired` como faria para a cache ou para a base de dados.

## `App\Services\LinkStreamRemover`

Percorre `encurtador:fila` à procura das entradas de um slug e remove-as com
`XACK` + `XDEL`. O `XACK` vem primeiro para não deixar o id no PEL do consumer
group; sem grupo, o `NOGROUP` é ignorado e o `XDEL` basta. O stream não tem
índice por slug, por isso a operação é uma varredura — aceitável porque o stream
só contém entradas ainda não confirmadas.

## `App\Services\LinkStreamConsumer`

Lê o stream em lotes, projeta o lote no MySQL e confirma-o. A confirmação passou a
ser `XACK` seguido de `XDEL`; o `XTRIM` remove o que já estava confirmado antes
desta alteração e mantém apenas as entradas pendentes. Uma entrada inválida fica
pendente e é registada em log; a recuperação de pendentes (`XAUTOCLAIM`) e a
dead-letter continuam em aberto.

### O que o `LinkService` não faz

Não autoriza nada. Não há `LinkPolicy`, e `delete()` e `listForUser()` pressupõem que
quem chama já verificou a posse. A verificação está decidida em `docs/decisoes.md`;
só não está escrita.

Ver também: [Redis Function](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-05-redis-function) · [DTOs](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-03-dtos) · [Excepções](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-04-exceptions)

[Voltar ao índice](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)

# Diagrama Entidade-Relacionamento

## Escopo

Este DER representa as quatro entidades de domínio do EncurtaLink. O cache de slugs e a fila de clicks são responsabilidades de infraestrutura e não são modelados como entidades de domínio.

```mermaid
erDiagram
    users ||--o{ links : "cria"
    links ||--o{ clicks : "recebe"
    users ||--o{ password_reset_tokens : "solicita"

    users {
        bigint id PK
        varchar name
        varchar email UK
        timestamp email_verified_at "nullable"
        varchar password
        varchar remember_token "nullable"
        timestamp created_at
        timestamp updated_at
    }

    links {
        bigint id PK
        varchar slug UK
        text original_url
        bigint user_id FK "nullable"
        timestamp expires_at "nullable"
        timestamp deleted_at "nullable"
        timestamp created_at
        timestamp updated_at
    }

    clicks {
        bigint id PK
        bigint link_id FK
        varchar ip "nullable"
        varchar user_agent "nullable"
        varchar referer "nullable"
        timestamp clicked_at
    }

    password_reset_tokens {
        varchar email PK
        varchar token
        timestamp created_at "nullable"
    }
```

## Observações

- `users.email` é único e identifica o usuário para autenticação.
- `password_reset_tokens` não possui foreign key para `users`; o vínculo é feito por `email`, conforme a migration do esqueleto do Laravel (`0001_01_01_000000_create_users_table.php`). A relação no diagrama é apenas ilustrativa.
- `links.user_id` pode ser nulo para preservar o destino de links criados antes da remoção de um usuário. Quando preenchido, referencia `users.id`.
- `links.slug` usa collation `utf8mb4_0900_as_cs`, e não a collation por omissão, para que o índice único distinga maiúsculas de minúsculas. Ver [O formato do slug](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/dicionario-de-dados#o-formato-do-slug).
- `links.deleted_at` marca o soft delete. A linha apagada continua a ocupar o slug no índice único, o que impede o consumidor de a ressuscitar.
- `clicks.link_id` referencia `links.id` com remoção em cascata.
- Não existe entidade `sessions`: `SESSION_DRIVER=file` armazena as sessões em `storage/framework/sessions/`.

## Índices e integridade

| Tabela | Índice ou constraint | Finalidade |
|---|---|---|
| `users` | `email` único | Evitar contas duplicadas |
| `links` | `slug` único, collation `utf8mb4_0900_as_cs` | Resolver o redirecionamento público de forma determinística, distinguindo a caixa |
| `links` | `user_id` | Filtrar links por usuário |
| `links` | `expires_at` | Filtrar links expirados |
| `clicks` | `(link_id, clicked_at)` | Consultas de analytics por link e período |
| `clicks` | FK `link_id` | Integridade e cascata na remoção do link |

## Chaves de Redis

As chaves recebem o prefixo da conexão (`REDIS_PREFIX`), e por isso o mesmo
prefixo que a fila de jobs do Laravel. A função `gerar_slug` não procura o
prefixo: recebe os nomes já prefixados em `keys[1]` e `keys[2]` e usa-os como
chegam. É isso que mantém a fila no mesmo namespace do resto.

| Chave lógica | Tipo | Escrita por | Finalidade |
|---|---|---|---|
| `encurtador:contador` | String | `gerar_slug`, com `INCR` | Sequência que origina os slugs |
| `encurtador:fila` | Stream | `gerar_slug`, com `XADD`; consumidor, com `XACK`/`XDEL`/`XTRIM` | Registo de cada link criado enquanto aguarda persistência no MySQL |
| `link:{slug}` | String | Laravel | Cache do destino, com TTL |

O registo na fila tem três campos: `url` (o destino), `slug` (o identificador
atribuído) e `usuario` (o id do autor, ou string vazia quando o link é
anónimo). O `usuario` existe sempre, mesmo vazio, porque um registo por
consumidor implica que todas as entradas tenham os mesmos campos; o consumidor
converte a string vazia no `user_id` nulo que `links` aceita.

## Da fila para o MySQL

A reserva do slug e o registo na fila acontecem dentro da mesma Redis Function,
em uma única execução atómica. Um slug devolvido tem sempre o seu registo, e um
registo corresponde sempre a um slug que ninguém mais recebeu. Não há estado
intermédio em que um dos dois exista sem o outro.

O caminho quente deixa de escrever no MySQL: o MySQL passa a ser a projecção da
fila, e não o sítio onde o link é criado. O índice único de `links.slug` continua
a ser a autoridade final — é ele que resolve uma colisão caso o contador se
perca, e o consumidor tem de repetir a operação nesse caso.

O id que o Redis atribui a cada entrada serve de chave de deduplicação: um
reenvio da mesma escrita carrega o mesmo slug, e o índice único resolve o
duplicado. Uma lista simples (`RPUSH`/`BRPOP`) perderia o registo se o
consumidor morresse depois de remover a entrada; um stream mantém a entrada
pendente até ser confirmada com `XACK`. Depois da confirmação, o consumidor
remove a entrada com `XDEL` e usa `XTRIM` para limpar o histórico já confirmado.
É isso que deixa no stream apenas o que ainda não pode ser lido no MySQL; sem
essa limpeza, a leitura de emergência encontraria links antigos no stream e nunca
chegaria à base de dados.

A cache `link:{slug}` é escrita pela função no momento da criação, com
`{url, exp}`, e é reescrita pelo Laravel com `id` depois de uma leitura ao MySQL.
Uma exclusão substitui o valor por `{"deleted":true}`. As escritas normais usam
`SET NX`, pelo que não sobrepõem esse tombstone. A função recebe o prefixo
completo em `ARGV`, porque escritas feitas em Lua não recebem o prefixo que o
phpredis aplica; uma chave criada fora do prefixo ficaria invisível a quem lê com
prefixo.

## Tabelas de infraestrutura

As migrations padrão do Laravel também criam `cache`, `cache_locks`, `jobs`, `job_batches` e `failed_jobs`. Elas não fazem parte do modelo de domínio. Nesta implantação, cache e fila usam Redis; `failed_jobs` permanece disponível para o registro de jobs que falham, conforme a configuração da fila.

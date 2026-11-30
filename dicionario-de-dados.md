# Dicionário de Dados

## Nota sobre sessões

A sessão da aplicação usa o driver `file` e é armazenada em `storage/framework/sessions/`. Portanto, não existe uma tabela `sessions` no MySQL. O cache de slugs e as filas usam Redis.

## Convenções

- Motor: MySQL 8.
- Charset: `utf8mb4`.
- Collation: `utf8mb4_unicode_ci`.
- Excepção: `links.slug` usa `utf8mb4_0900_as_cs`, porque distingue maiúsculas de minúsculas. Ver [O formato do slug](#o-formato-do-slug).
- Datas e horas: `TIMESTAMP`.
- Identificadores: `BIGINT UNSIGNED` com auto-incremento, exceto quando indicado.
- Valores nulos são explicitamente permitidos apenas quando indicado.

## `users`

Armazena as contas autenticadas e os dados necessários ao esqueleto de autenticação do Laravel.

| Coluna | Tipo | Nulo | Chave/índice | Descrição |
|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | Não | PK | Identificador do usuário |
| `name` | VARCHAR(255) | Não | — | Nome exibido na interface |
| `email` | VARCHAR(255) | Não | UK | E-mail de autenticação |
| `email_verified_at` | TIMESTAMP | Sim | — | Data de confirmação do e-mail |
| `password` | VARCHAR(255) | Não | — | Hash da senha |
| `remember_token` | VARCHAR(100) | Sim | — | Token de “lembrar-me” |
| `created_at` | TIMESTAMP | Não | — | Data de criação |
| `updated_at` | TIMESTAMP | Não | — | Data da última atualização |

## `password_reset_tokens`

Armazena tokens temporários de recuperação de senha. Não possui foreign key para `users`; a associação é feita pelo campo `email`.

| Coluna | Tipo | Nulo | Chave/índice | Descrição |
|---|---|---|---|---|
| `email` | VARCHAR(255) | Não | PK | E-mail do usuário solicitante |
| `token` | VARCHAR(255) | Não | — | Token aleatório de recuperação |
| `created_at` | TIMESTAMP | Sim | — | Data de criação do token |

## `links`

Armazena os links encurtados e seus destinos.

| Coluna | Tipo | Nulo | Chave/índice | Descrição |
|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | Não | PK | Identificador do link |
| `slug` | VARCHAR(10) | Não | UK | Identificador público em `/r/{slug}`; collation `utf8mb4_0900_as_cs` |
| `original_url` | TEXT | Não | — | URL de destino |
| `user_id` | BIGINT UNSIGNED | Sim | IDX, FK | Autor do link; nulo para preservar o destino |
| `expires_at` | TIMESTAMP | Sim | IDX | Data de expiração; nulo significa sem expiração |
| `deleted_at` | TIMESTAMP | Sim | — | Soft delete; nulo significa ativo |
| `created_at` | TIMESTAMP | Não | — | Data de criação |
| `updated_at` | TIMESTAMP | Não | — | Data da última atualização |

Regras:

- `slug` aceita apenas `[0-9A-Za-z]` — base 62 —, com 4 a 10 caracteres.
- `slug` é sensível à caixa: `Ab3` e `ab3` são slugs distintos. Não há normalização para minúsculas.
- O destino deve usar os esquemas `http` ou `https`.
- A remoção faz soft delete (`deleted_at`) e remove os clicks em cascata.
- O slug de uma linha soft-deleted continua no índice único, pelo que não pode ser reutilizado enquanto a linha existir.

### O formato do slug

O gerador emite base 62 com 62 símbolos distintos, pelo que `Ab3` e `ab3` são
slugs diferentes. Isso obriga a `links.slug` a usar uma collation sensível à
caixa, e é a razão da excepção às convenções acima.

Sem ela, o índice único trataria os dois como o mesmo e o gerador ficaria
preso: `gerar_slug` devolveria um valor que o MySQL recusa, e quem chamou
ficaria sem link e sem registo na fila de persistência. Com `utf8mb4_0900_as_cs`
o índice continua a rejeitar o slug exactamente igual e deixa passar o que só
difere na caixa.

O underscore e o hífen ficam fora do contrato: nenhum link os produz. E o
tamanho é limitado a 10 caracteres porque é o que a coluna suporta; a função
recusa um id que não caiba, em vez de emitir um slug que o MySQL rejeitaria.

## `clicks`

Armazena os eventos de acesso usados pelo dashboard de analytics. A tabela é a fonte de verdade dos cliques; o Redis é apenas cache e transporte da fila.

| Coluna | Tipo | Nulo | Chave/índice | Descrição |
|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | Não | PK | Identificador do clique |
| `link_id` | BIGINT UNSIGNED | Não | IDX, FK | Link que recebeu o clique |
| `ip` | VARCHAR(45) | Sim | — | Endereço de origem |
| `user_agent` | VARCHAR(512) | Sim | — | Navegador e dispositivo |
| `referer` | VARCHAR(512) | Sim | — | Origem do tráfego |
| `clicked_at` | TIMESTAMP | Não | IDX | Data e hora do clique |

O índice composto `(link_id, clicked_at)` suporta a consulta de total e de série diária por link.

## Relações

```text
users 1 ─── N links
links 1 ─── N clicks
users 1 ─── N password_reset_tokens (por e-mail, sem FK)
```

## Tabelas de infraestrutura

As migrations do Laravel para cache e filas criam `cache`, `cache_locks`, `jobs`, `job_batches` e `failed_jobs`. Essas tabelas não pertencem ao domínio do EncurtaLink. Com `CACHE_STORE=redis` e `QUEUE_CONNECTION=redis`, o cache e o processamento normal da fila não usam as tabelas `cache`, `cache_locks` e `jobs`; `failed_jobs` continua reservada para o registro de falhas, conforme a configuração do Laravel.

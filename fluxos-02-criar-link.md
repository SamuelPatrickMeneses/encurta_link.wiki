# 02 — Fluxo de Criação de Link (autenticado)

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant B as Navegador (HTMX)
    participant L as Laravel (LinkController)
    participant R as Redis

    U->>B: Cola URL + (opcional) data de expiração
    B->>L: POST /links (HTMX)
    L->>L: StoreLinkRequest (valida URL, expiração)
    L->>L: calcula o TTL: min(86400, exp - now), ou 0 se exp já passou
    alt Validação falha
        L-->>B: 422 + partial com erro
        B-->>U: Exibe erro inline
    else Válido
        L->>R: FCALL gerar_slug 2 encurtador:contador encurtador:fila<br/>url user_id exp ttl prefixo_cache
        R->>R: INCR contador, XADD na fila, e SET link:{slug} = {url, exp} EX ttl
        R-->>L: slug (4-10 chars, [0-9A-Za-z])
        L->>L: Renderiza partial _card.blade.php
        L-->>B: HTML do card
        B->>B: hx-swap="afterbegin" insere no topo
        B-->>U: Novo link visível sem reload
    end
```

A reserva do slug, o registo na fila e a escrita da cache correm dentro da mesma
Redis Function, numa execução atómica: o slug devolvido tem sempre o registo
correspondente, um registo corresponde sempre a um slug que ninguém mais recebeu, e
o link responde a `/r/{slug}` assim que é criado — sem esperar pelo consumidor.

O TTL chega à função já calculado. A regra `min(86400, exp - now)` vive na
aplicação, num sítio só, e a função limita-se a aplicá-lo. `prefixo_cache` também
chega pronto e **completo**, com o prefixo do phpredis incluído: a função é que
constrói a chave, e dentro do Lua o servidor não sabe nada do prefixo do cliente.
Ver `docs/decisoes.md`.

O valor cacheado guarda o destino **e** a data de expiração, não só o destino. O
`exp` é o que permite distinguir um link expirado de um slug inexistente num
acerto de cache, e sem ele o `link:{slug}` continuaria a ser servido durante as 24
horas do TTL mesmo depois de o link ter expirado.

São três campos: `{url, exp, id}`. A função escreve só `{url, exp}`, porque no
momento da criação a linha ainda não existe e não há `id` para guardar. O `id` só
entra na cache na sequência de uma leitura ao MySQL, que reescreve a entrada. A
distinção não é cosmética: é o que decide se a resolução devolve a entidade `Link`
ou um `LinkDTO`, e o tecto de 24 h é o que dá a essa reescrita a hipótese de
acontecer.

O `INSERT` em `links` deixa de acontecer no pedido. O MySQL passa a ser a
projecção da fila, preenchida por um consumidor que lê o stream, insere o link e
confirma a entrada com `XACK`. O `id` da linha deixa de ser devolvido ao
pedido, o que obriga o card a ser renderizado sem ele.

A consequência para o utilizador é que o link existe e responde em `/r/{slug}`
antes de estar em `links`. Como o dashboard lista a partir do MySQL, o card
novo só aparece na lista depois de o consumidor correr. O consumidor confirma
cada linha com `XACK` e remove a entrada com `XDEL`; o `XTRIM` limpa o histórico
já confirmado, para o stream conservar apenas o que ainda não está na base de
dados. Se a cache for evictada nesse intervalo, a leitura encontra a entrada
pendente no stream antes de tentar o MySQL.

## Rotas deste fluxo

| Método | Rota | Acesso | Limite |
|---|---|---|---|
| `POST` | `/links` | `auth` | nenhum |

É a única rota de criação da aplicação. Não há endpoint rápido nem criação
anónima, e a rota não aplica `throttle`: cada pedido autenticado consome um
`INCR`, um `XADD` no stream e um `INSERT` em `links` feito pelo consumidor, sem
tecto superior. A protecção contra abuso, se vier a ser necessária, tem de ser
decidida aqui.
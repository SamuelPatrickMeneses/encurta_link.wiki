# 03 — Fluxo de Redirecionamento (`/r/{slug}`)

O redirecionamento é público. A resolução prioriza o cache Redis, consulta o stream de entradas ainda não confirmadas em caso de cache miss, recorre ao MySQL em último caso, diferencia links expirados de slugs inexistentes e despacha o registo do clique de forma assíncrona.

Um link apagado deixa na cache um tombstone `{"deleted":true}`. Se a chave contiver esse marcador, a resolução termina em 404 sem consultar o stream nem o MySQL.

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante
    participant B as Navegador
    participant L as Laravel (RedirectController)
    participant R as Redis
    participant DB as MySQL
    participant Q as Fila (Redis)
    participant W as Worker (queue)

    U->>B: Clica em /r/abc123
    B->>L: GET /r/abc123

    L->>R: GET link:abc123
    alt Cache HIT
        R-->>L: {url, exp, id?}
    else Cache MISS
        R-->>L: null
        L->>R: XRANGE encurtador:fila
        alt Entrada pendente encontrada
            R-->>L: {url, slug, exp?}
        else Sem entrada pendente
            L->>DB: SELECT links WHERE slug = 'abc123'
            alt Não encontrado
                DB-->>L: null
                L-->>B: 404 Not Found
                B-->>U: Página de erro
            else Encontrado
                DB-->>L: {id, original_url, expires_at}
                L->>R: SET link:abc123 = {url, exp, id} EX 86400 (limitado por expires_at)
            end
        end
    end

    L->>L: Link expirado?
    alt Expires_at < now
        L-->>B: 410 Gone
        B-->>U: "Link expirado"
    else Válido
        L->>Q: PUSH RegisterClick(link_id, ip, ua, referer)
        Note over Q: Dispatch assíncrono — não bloqueia
        L-->>B: HTTP 302 Location: {url}
        B->>U: Redireciona para URL original

        par Processamento assíncrono
            W->>Q: POP job
            W->>DB: INSERT clicks (link_id, ip, ua, referer, clicked_at)
        end
    end
```

## Consequência de a criação ser assíncrona

Com a fila de criação, o `INSERT` em `links` deixou de acontecer no pedido: o
MySQL passa a ser a projecção do stream, preenchida por um consumidor. Isso
cria um intervalo, curto mas real, em que `/r/{slug}` já responde e a linha
ainda não existe.

O caminho do cache não levanta problema para o redirecionamento, porque
`link:{slug}` é escrito no pedido de criação: o destino e a expiração já lá estão
e o 302 sai sem tocar no MySQL. O que esse valor não tem é o `id`, e é aí que o
problema aparece. A resolução devolve um `LinkDTO` em vez da entidade `Link`
enquanto o `id` não existir, e o `link_id` do registo de clique só existe depois
de o consumidor da fila de criação correr. Se o job de clique chegar primeiro, o
`INSERT` em `clicks` falha por foreign key.

Se a cache for evictada antes de o consumidor correr, a leitura procura o slug
nas entradas ainda pendentes do stream. O consumidor remove cada entrada
confirmada com `XACK` + `XDEL` e limpa o histórico confirmado com `XTRIM`, pelo
que o stream só contém o que ainda não pode ser encontrado no MySQL. Uma entrada
encontrada no stream devolve `LinkDTO` e respeita o `exp`; o MySQL fica para
quando nem a cache nem o stream resolvem o slug.

Resolver o `id` no job de clique obriga a que o job carregue o `slug` e resolva o
`link_id` no momento de ser processado, e não no momento do clique; nesse
intervalo o consumidor de cliques tem de reter a entrada até que a linha exista.
Isto é uma alteração ao fluxo de cliques e não foi implementada: fica em
aberto.
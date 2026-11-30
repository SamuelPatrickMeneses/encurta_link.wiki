# 05 — Fluxo de Edição e Exclusão

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant B as Navegador (HTMX)
    participant L as Laravel (LinkController)
    participant P as LinkPolicy
    participant R as Redis
    participant DB as MySQL

    Note over U,DB: Editar
    U->>B: Clica "Editar" no card
    B->>L: GET /links/{id}/edit (HTMX)
    L->>P: authorize('update', link)
    alt Não é dono
        L-->>B: 403 Forbidden
    else Dono
        L-->>B: Partial form de edição
        U->>B: Altera URL/expiração + salva
        B->>L: PUT /links/{id} (HTMX)
        L->>P: authorize('update', link)
        L->>DB: UPDATE links
        L->>R: DEL link:{slug}
        L-->>B: Partial _card atualizado
        B->>B: hx-swap="outerHTML" substitui card
    end

    Note over U,DB: Excluir
    U->>B: Clica "Remover"
    B->>B: hx-confirm abre modal
    U->>B: Confirma
    B->>L: DELETE /links/{id} (HTMX)
    L->>P: authorize('delete', link)
    alt Não é dono
        L-->>B: 403
    else Dono
        L->>R: SET link:{slug} = {"deleted":true} EX 86400
        L->>R: XACK + XDEL das entradas do slug no stream
        L->>DB: UPDATE links SET deleted_at (soft delete)
        L-->>B: 200 No Content
        B->>B: hx-swap="outerHTML" remove card
    end
```

## Remoção garantida

O tombstone `{"deleted":true}` é escrito antes de tudo. A partir daí, qualquer
leitura desse slug recebe `LinkNotFound` sem consultar o stream nem o MySQL.
As escritas normais de cache usam `SET NX`, pelo que uma leitura que tenha
começado antes do tombstone não consegue repor o destino antigo.

As entradas pendentes do stream são confirmadas e removidas com `XACK` + `XDEL`.
O consumidor pode já ter um lote em memória; se inserir depois do `DELETE`, o
índice único de `links.slug` encontra a linha soft-deleted e o `insertOrIgnore`
não a ressuscita.

Se a remoção do stream ou o `UPDATE` falharem, a cache é limpa com `forget()` e o
erro propaga. O link continua na base de dados e a leitura seguinte repovoa a
cache. As linhas soft-deleted ficam por apagar fisicamente; a purga é uma tarefa
posterior.

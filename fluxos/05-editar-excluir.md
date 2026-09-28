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
        L->>R: DEL link:{slug}
        L->>DB: DELETE links (cascade em clicks)
        L-->>B: 200 No Content
        B->>B: hx-swap="outerHTML" remove card
    end
```
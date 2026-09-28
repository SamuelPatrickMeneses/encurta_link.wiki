# 06 — Ciclo de Vida do Link

```mermaid
stateDiagram-v2
    [*] --> Criado : POST /links (autenticado)
    Criado --> Ativo : slug reservado via FCALL + cache populado
    Ativo --> Ativo : clique (registra async)
    Ativo --> Expirado : expires_at < now
    Ativo --> Deletado : DELETE pelo dono
    Ativo --> Editado : PUT (URL/expiração)
    Editado --> Ativo : cache invalidado + repopulado
    Expirado --> Deletado : DELETE ou cleanup
    Deletado --> [*]

    note right of Ativo
        GET /r/{slug} → 302
    end note

    note right of Expirado
        GET /r/{slug} → 410
    end note

    note right of Deletado
        GET /r/{slug} → 404
    end note
```
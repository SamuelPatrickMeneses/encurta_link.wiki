# 08 — Fluxo de Expiração e Cleanup

```mermaid
flowchart TD
    A[Scheduler: todo dia 03:00] --> B[Artisan command link:cleanup]
    B --> C[SELECT links WHERE expires_at <= now]
    C --> D{Encontrou links expirados?}
    D -- Não --> E[Fim]
    D -- Sim --> F[Para cada link]

    F --> G["Tombstone ou DEL em link:{slug}"]
    G --> H{Política?}

    H -- "Manter histórico" --> I[Marcar como expirado<br/>ou deixar para 410]
    H -- "Remover" --> J[Soft delete em links<br/>e remover entradas do stream]

    I --> K[Próximo link]
    J --> K
    K --> F

    E --> L[Log: X links processados]

    style A fill:#e0e7ff
    style L fill:#dcfce7
```
# 04 — Fluxo de Registro de Clique (assíncrono)

```mermaid
flowchart TD
    A[RedirectController<br/>dispatch RegisterClick] --> B[Job entra na fila Redis]
    B --> C{Worker disponível?}
    C -- Não --> D[Job aguarda na fila]
    D --> C
    C -- Sim --> E[Worker pega job]

    E --> F[INSERT INTO clicks]
    F --> G{Sucesso?}
    G -- Não --> H[Retry 3x com backoff]
    H --> I{Ainda falha?}
    I -- Sim --> J[Move para failed_jobs]
    I -- Não --> F
    G -- Sim --> K[Job concluído]

    K --> L[Opcional:<br/>incrementa contador<br/>no Redis]

    style A fill:#dbeafe
    style K fill:#dcfce7
    style J fill:#fee2e2
```
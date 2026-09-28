# 09 — Mapa de Navegação (user journey)

```mermaid
flowchart LR
    subgraph Público
        A["/"] --> B["/login"]
        A --> C["/register"]
        A --> D["/r/{slug}"]
    end

    subgraph Autenticado
        B --> E["/dashboard"]
        C --> E
        E --> F["POST /links"]
        E --> G["GET /links/{id}/edit<br/>PUT /links/{id}"]
        E --> H["DELETE /links/{id}"]
        E --> I["GET /links/{id}/stats"]
        E --> J["POST /logout"]
    end

    D --> K[302 → URL original]

    style A fill:#e0e7ff
    style E fill:#dcfce7
    style K fill:#fef3c7
```

`/links` não aparece como nó porque não é um sítio para onde se navega: é o
fragmento que o [fluxo 07](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard) pede por HTMX para substituir
a lista dentro de `/dashboard`.

As rotas de cada nó estão detalhadas no fluxo correspondente: o ciclo de sessão
em [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao), a criação em [02](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-02-criar-link), a edição e
remoção em [05](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-05-editar-excluir), e os fragmentos do dashboard em
[07](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard).

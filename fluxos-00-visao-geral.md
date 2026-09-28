# 00 — Fluxo Geral da Aplicação

A visão geral do EncurtaLink descreve a navegação entre rotas públicas e autenticadas, as operações de CRUD de links, o redirecionamento e as exceções esperadas.

```mermaid
flowchart TD
    A[Visitante acessa /] --> B{Está logado?}
    B -- Não --> C[Landing pública]
    B -- Sim --> D[Dashboard]

    C --> F[Ação: login/cadastro]
    C --> G["Acessa /r/{slug}"]

    F --> J[POST /login ou /register]
    J --> D

    D --> K[CRUD de links]
    K --> K1[Criar link]
    K --> K2[Editar link]
    K --> K3[Excluir link]
    K --> K4[Ver analytics]

    G --> L{Slug existe?}
    L -- Não --> M[404]
    L -- Sim --> N{Expirado?}
    N -- Sim --> O[410 Gone]
    N -- Não --> P[302 Redirect<br/>+ registra clique async]

    style A fill:#e0e7ff
    style P fill:#dcfce7
    style M fill:#fee2e2
    style O fill:#fef3c7
```

## Rotas deste fluxo

| Método | Rota | Acesso | Comportamento |
|---|---|---|---|
| `GET` | `/` | público | Visitante sem sessão vê a landing; com sessão é reencaminhado para `/dashboard` |

A landing é a única rota da aplicação que se comporta de duas maneiras
consoante o estado da sessão, e é a única que não exige nem proíbe autenticação.
Essa ambiguidade é deliberada: quem chega por uma campanha ou por um link
partilhado não deve ver um formulário de login antes de perceber de que se trata,
e quem já entrou não deve ver a landing.

Daqui partem as duas saídas — `/login` e `/register`, detailed no
[fluxo 01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) — e o acesso directo ao redireccionamento em
`/r/{slug}`, detailed no [fluxo 03](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-03-redirecionamento).

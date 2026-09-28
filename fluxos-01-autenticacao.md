# 01 — Fluxo de Autenticação

> **Não implementado.** Nenhuma das rotas desta página existe: não há
> `routes/auth.php`, não há views de login, e o Breeze não está instalado. A página
> descreve o comportamento pretendido. O que existe hoje está em
> [Modelos](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-01-models).

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant B as Navegador
    participant L as Laravel
    participant DB as MySQL

    Note over U,DB: Cadastro
    U->>B: Acede a /register
    B->>L: GET /register (formulário em branco)
    L-->>B: 200 + formulário
    B-->>U: Exibe o formulário
    U->>B: Preenche e submete
    B->>L: POST /register (name, email, password)
    L->>L: Valida (email único, senha forte)
    alt Dados inválidos
        L-->>B: 422 + erros de validação
        B-->>U: Exibe erros no formulário
    else Dados válidos
        L->>DB: INSERT users
        DB-->>L: id gerado
        L->>L: Hash bcrypt da senha
        L->>B: Sessão criada + redirect /dashboard
        B-->>U: Dashboard
    end

    Note over U,DB: Login
    U->>B: Acede a /login
    B->>L: GET /login (formulário em branco)
    L-->>B: 200 + formulário
    B-->>U: Exibe o formulário
    U->>B: Preenche e submete
    B->>L: POST /login (email, password)
    L->>DB: SELECT users WHERE email = ?
    DB-->>L: utilizador ou null
    alt Credenciais inválidas
        L-->>B: Redirect + erro genérico
        B-->>U: "Credenciais inválidas"
    else Credenciais válidas
        L->>L: Hash::check(password)
        L->>L: Cria sessão em file
        L->>B: Redirect /dashboard
        B-->>U: Dashboard
    end

    Note over U,DB: Logout
    U->>B: Clique em sair
    B->>L: POST /logout
    L->>L: Destrói a sessão
    L->>B: Redirect /
    B-->>U: Landing pública
```

## Rotas deste fluxo

| Método | Rota | Acesso | Papel |
|---|---|---|---|
| `GET` | `/register` | `guest` | Formulário de cadastro em branco |
| `POST` | `/register` | `guest` | Cria o utilizador e inicia sessão |
| `GET` | `/login` | `guest` | Formulário de login em branco |
| `POST` | `/login` | `guest` | Valida as credenciais e inicia sessão |
| `POST` | `/logout` | `auth` | Destrói a sessão e volta à landing |

As quatro primeiras são as que o Breeze gera, se vier a ser usado; `POST /logout` é `POST` e não `GET` porque muda estado — um `GET` disparado por um `<img>` ou por um prefetch terminaria a sessão de quem só passou pelo link.

O `guest` nas quatro primeiras é o que impede um utilizador autenticado de voltar ao formulário de login: o middleware redirecciona-o para `/dashboard` em vez de o mostrar. E `auth` em `/logout` é o inverso — sem sessão não há nada para destruir, e o pedido é rejeitado.

Depois do login e do cadastro, o destino é `/dashboard`, que é a página descrita no [fluxo 07](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard): o `/dashboard` devolve a página e é `/links` que devolve o fragmento que o HTMX substitui dentro dela.

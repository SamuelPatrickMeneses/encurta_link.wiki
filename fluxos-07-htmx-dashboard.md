# 07 — Fluxo HTMX no Dashboard

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant B as Navegador (HTMX)
    participant L as Laravel
    participant DB as MySQL

    Note over U,DB: Carga da página
    U->>B: Acede a /dashboard
    B->>L: GET /dashboard (page request)
    L->>DB: SELECT links do utilizador
    DB-->>L: linhas
    L-->>B: 200 + dashboard.blade.php
    B-->>U: Formulário de criação, busca e lista já preenchida

    Note over U,L: Busca com debounce
    U->>B: Digita "promo" na busca
    B->>B: hx-trigger="keyup changed delay:300ms"
    B->>L: GET /links?q=promo (HX-Request)
    L->>L: Filtra por slug LIKE %promo%
    L-->>B: Partial _list.blade.php
    B->>B: hx-target="#links-list" swap

    Note over U,L: Paginação
    U->>B: Clica "Página 2"
    B->>L: GET /links?page=2 (HX-Request)
    L-->>B: Partial _list com novos cards
    B->>B: Substitui conteúdo do container

    Note over U,L: Polling de analytics
    loop A cada 30s
        B->>L: GET /links/{id}/stats (HX-Request)
        L-->>B: Partial _stats com números atualizados
        B->>B: hx-swap="innerHTML" atualiza só o contador
    end
```

## Rotas deste fluxo

| Método | Rota | Papel | Pedido |
|---|---|---|---|
| `GET` | `/dashboard` | Página: formulário de criação, busca, lista e contadores | Normal |
| `GET` | `/links` | Fragmento da lista, para busca e paginação | `HX-Request` |
| `GET` | `/links/{id}/stats` | Fragmento dos contadores de um link | `HX-Request` |

As três exigem utilizador autenticado.

A separação entre `/dashboard` e `/links` é o que evita recarregar a página:
`/dashboard` devolve a página completa, e é o partial `_list.blade.php` — devolvido
por `/links` — que o HTMX substitui dentro dela quando a busca muda. Se `/links`
devolverse a página inteira, cada tecla da busca recarregaria o formulário de
criação e a página saltaria a cada procura.

Em `/links/{id}/edit`, `/links/{id}` e `/links/{id}/stats` o `{id}` é o id da
linha em `links`, e não o slug, para não haver duas formas de identificar o
mesmo link na mesma secção da interface.

## Âmbito da listagem

A listagem é **apenas do utilizador autenticado**: `WHERE user_id = ?`. Um link
anónimo, com `user_id` nulo, não aparece na lista de ninguém.

A hipótese contrária está descartada por uma consequência directa: o
[fluxo 05](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-05-editar-excluir) verifica a posse antes de editar e excluir, pelo
que uma listagem global mostraria ao utilizador cards que ele não pode tocar, e o
clique seguinte devolveria 403.

A busca é `slug LIKE %termo%` sobre a collation da coluna, que é
`utf8mb4_0900_as_cs`. É **sensível à caixa**: `PROMO` não encontra `promo`. É a
mesma collation que sustenta o base 62, e a busca de um slug exacto tem de a
respeitar para não confundir `Ab3` com `ab3`. `%`, `_` e `\` são escapados e
procurados como literais, para que um termo com `%` não devolva a lista inteira.

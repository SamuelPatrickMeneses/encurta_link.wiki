# EncurtaLink — Wiki

Documentação técnica e de produto do EncurtaLink, um encurtador de links com Laravel, HTMX, Redis e MySQL.

Este repositório é o [GitHub Wiki](https://github.com/SamuelPatrickMeneses/encurta_link/wiki) do projecto e está ligado ao repositório principal como submódulo em `docs/wiki`.

## Modelo de dados

- [DER](der.md) — diagrama entidade-relacionamento das quatro entidades de domínio.
- [Dicionário de dados](dicionario-de-dados.md) — campos, tipos, índices e regras.

## Componentes

Uma página por tipo de componente, e só para o que existe em código. A [visão geral](componentes/00-visao-geral.md) lista também o que ainda não tem página, e porquê — em vez de deixar o leitor descobrir por ausência.

| Componente | Página | O que está lá |
|---|---|---|
| Modelos | [`Link` e `User`](componentes/01-models.md) | Colunas, `isExpired()`, e a diferença de atributos escondidos entre os dois |
| Serviços | [`LinkService`](componentes/02-services.md) | Os cinco métodos, o contrato da cache e a regra do TTL |
| DTOs | [`LinkDTO`](componentes/03-dtos.md) | Porque existe e quando sai, em vez de um `Link` |
| Excepções | [`LinkExpired` e `LinkNotFound`](componentes/04-exceptions.md) | As fábricas e quem as apanha — hoje, ninguém |
| Redis Function | [`gerar_slug`](componentes/05-redis-function.md) | Base 62, atomicidade, contrato de `ARGV` e o carregamento no arranque |

## Diagramas de fluxo

| # | Fluxo | Ficheiro |
|---|---|---|
| 00 | [Visão geral](fluxos/00-visao-geral.md) | Navegação entre rotas públicas e autenticadas |
| 01 | [Autenticação](fluxos/01-autenticacao.md) | Cadastro, login e logout com Breeze |
| 02 | [Criar link](fluxos/02-criar-link.md) | Criação via formulário no dashboard |
| 03 | [Redirecionamento](fluxos/03-redirecionamento.md) | `GET /r/{slug}`, cache, expiração e 302 |
| 04 | [Registar clique](fluxos/04-registrar-clique.md) | Job assíncrono na fila Redis |
| 05 | [Editar e excluir](fluxos/05-editar-excluir.md) | Autorização, actualização e cache |
| 06 | [Ciclo de vida](fluxos/06-ciclo-de-vida.md) | Estados criado, activo, expirado e removido |
| 07 | [HTMX no dashboard](fluxos/07-htmx-dashboard.md) | Página `/dashboard`, busca, paginação e polling |
| 08 | [Cleanup](fluxos/08-cleanup.md) | Rotina agendada de expiração |
| 09 | [Jornada do utilizador](fluxos/09-jornada.md) | Mapa de navegação público e autenticado |

O [fluxo de redireccionamento](fluxos/03-redirecionamento.md) é o diagrama central do projecto: demonstra cache Redis, distinção entre 404 e 410 e registo assíncrono de cliques.

## Rotas

Todas as rotas da aplicação. `auth` exige sessão iniciada; `guest` é o inverso e
reencaminha quem já tem sessão para `/dashboard`.

| Método | Rota | Acesso | Fluxo |
|---|---|---|---|
| `GET` | `/` | público | [00](fluxos/00-visao-geral.md) |
| `GET` | `/r/{slug}` | público | [03](fluxos/03-redirecionamento.md) |
| `GET` | `/register` | `guest` | [01](fluxos/01-autenticacao.md) |
| `POST` | `/register` | `guest` | [01](fluxos/01-autenticacao.md) |
| `GET` | `/login` | `guest` | [01](fluxos/01-autenticacao.md) |
| `POST` | `/login` | `guest` | [01](fluxos/01-autenticacao.md) |
| `POST` | `/logout` | `auth` | [01](fluxos/01-autenticacao.md) |
| `GET` | `/dashboard` | `auth` | [07](fluxos/07-htmx-dashboard.md) |
| `GET` | `/links` | `auth` | [07](fluxos/07-htmx-dashboard.md) |
| `POST` | `/links` | `auth` | [02](fluxos/02-criar-link.md) |
| `GET` | `/links/{id}/edit` | `auth` | [05](fluxos/05-editar-excluir.md) |
| `PUT` | `/links/{id}` | `auth` | [05](fluxos/05-editar-excluir.md) |
| `DELETE` | `/links/{id}` | `auth` | [05](fluxos/05-editar-excluir.md) |
| `GET` | `/links/{id}/stats` | `auth` | [07](fluxos/07-htmx-dashboard.md) |

`POST /links` é a única rota de criação. `/links` e `/links/{id}/stats` são pedidos
por HTMX e devolvem partials, não páginas completas, e `/dashboard` é a página que
os hospeda. O âmbito da listagem — se inclui só os links do utilizador ou todos —
está por confirmar; ver o [fluxo 07](fluxos/07-htmx-dashboard.md).

## Convenções

- A criação, edição e remoção de links exige utilizador autenticado; não existe criação anónima.
- As sessões são persistidas no sistema de ficheiros (`SESSION_DRIVER=file`).
- O cache e as filas usam Redis; o MySQL guarda o modelo de domínio.
- Slugs são gerados em base 62, limitados a `[0-9A-Za-z]{4,10}` e sensíveis à caixa. O underscore e o hífen não são gerados.
- A criação de um link não escreve no MySQL: a Redis Function `gerar_slug` reserva o slug e regista o link num stream, e um consumidor projecta essa fila em `links`. Ver [Da fila para o MySQL](der.md#da-fila-para-o-mysql).

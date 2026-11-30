# EncurtaLink — Wiki

Documentação técnica e de produto do EncurtaLink, um encurtador de links com Laravel, HTMX, Redis e MySQL.

Este repositório é o [GitHub Wiki](https://github.com/SamuelPatrickMeneses/encurta_link/wiki) do projecto e está ligado ao repositório principal como submódulo em `docs/wiki`.

## Processo

- [GitFlow](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/gitflow) — ramos permanentes e temporários, releases, tags e a migração do modelo anterior.

## Modelo de dados

- [DER](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/der) — diagrama entidade-relacionamento das quatro entidades de domínio.
- [Dicionário de dados](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/dicionario-de-dados) — campos, tipos, índices e regras.

## Interface

- [Telas e superfícies](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/telas) — conteúdo, interacções, dados e navegação de cada tela.

## Componentes

Uma página por tipo de componente, e só para o que existe em código. A [visão geral](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral) lista também o que ainda não tem página, e porquê — em vez de deixar o leitor descobrir por ausência.

| Componente | Página | O que está lá |
|---|---|---|
| Modelos | [`Link` e `User`](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-01-models) | Colunas, `isExpired()`, e a diferença de atributos escondidos entre os dois |
| Serviços | [`LinkService`](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-02-services) | Os cinco métodos, o contrato da cache e a regra do TTL |
| DTOs | [`LinkDTO`](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-03-dtos) | Porque existe e quando sai, em vez de um `Link` |
| Excepções | [`LinkExpired` e `LinkNotFound`](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-04-exceptions) | As fábricas e quem as apanha — hoje, ninguém |
| Redis Function | [`gerar_slug`](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-05-redis-function) | Base 62, atomicidade, contrato de `ARGV` e o carregamento no arranque |

## Diagramas de fluxo

Estes diagramas descrevem o **comportamento pretendido**, não o que está construído.
De um lado, o Redis, a função `gerar_slug`, o modelo e o serviço existem; do outro,
nenhum controller, rota ou job existe. A [visão geral dos componentes](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)
diz o que há e o que não há.

| # | Fluxo | Ficheiro |
|---|---|---|
| 00 | [Visão geral](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-00-visao-geral) | Navegação entre rotas públicas e autenticadas |
| 01 | [Autenticação](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) | Cadastro, login e logout |
| 02 | [Criar link](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-02-criar-link) | Criação via formulário no dashboard |
| 03 | [Redirecionamento](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-03-redirecionamento) | `GET /r/{slug}`, cache, expiração e 302 |
| 04 | [Registar clique](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-04-registrar-clique) | Job assíncrono na fila Redis |
| 05 | [Editar e excluir](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-05-editar-excluir) | Autorização, actualização e cache |
| 06 | [Ciclo de vida](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-06-ciclo-de-vida) | Estados criado, activo, expirado e removido |
| 07 | [HTMX no dashboard](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard) | Página `/dashboard`, busca, paginação e polling |
| 08 | [Cleanup](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-08-cleanup) | Rotina agendada de expiração |
| 09 | [Jornada do utilizador](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-09-jornada) | Mapa de navegação público e autenticado |

O [fluxo de redireccionamento](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-03-redirecionamento) é o diagrama central do projecto: demonstra cache Redis, distinção entre 404 e 410 e registo assíncrono de cliques.

## Rotas

Todas as rotas da aplicação. `auth` exige sessão iniciada; `guest` é o inverso e
reencaminha quem já tem sessão para `/dashboard`.

| Método | Rota | Acesso | Fluxo |
|---|---|---|---|
| `GET` | `/` | público | [00](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-00-visao-geral) |
| `GET` | `/r/{slug}` | público | [03](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-03-redirecionamento) |
| `GET` | `/register` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `POST` | `/register` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `GET` | `/login` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `POST` | `/login` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `GET` | `/forgot-password` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `POST` | `/forgot-password` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `GET` | `/reset-password/{token}` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `POST` | `/reset-password` | `guest` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `POST` | `/logout` | `auth` | [01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) |
| `GET` | `/dashboard` | `auth` | [07](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard) |
| `GET` | `/links` | `auth` | [07](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard) |
| `POST` | `/links` | `auth` | [02](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-02-criar-link) |
| `GET` | `/links/{id}/edit` | `auth` | [05](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-05-editar-excluir) |
| `PUT` | `/links/{id}` | `auth` | [05](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-05-editar-excluir) |
| `DELETE` | `/links/{id}` | `auth` | [05](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-05-editar-excluir) |
| `GET` | `/links/{id}/stats` | `auth` | [07](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard) |

`POST /links` é a única rota de criação. `/links` e `/links/{id}/stats` são pedidos
por HTMX e devolvem partials, não páginas completas, e `/dashboard` é a página que
os hospeda. O âmbito da listagem — se inclui só os links do utilizador ou todos —
está por confirmar; ver o [fluxo 07](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-07-htmx-dashboard).

## Convenções

- A criação, edição e remoção de links exige utilizador autenticado; não existe criação anónima.
- As sessões são persistidas no sistema de ficheiros (`SESSION_DRIVER=file`).
- O cache e as filas usam Redis; o MySQL guarda o modelo de domínio.
- Slugs são gerados em base 62, limitados a `[0-9A-Za-z]{4,10}` e sensíveis à caixa. O underscore e o hífen não são gerados.
- A criação de um link não escreve no MySQL: a Redis Function `gerar_slug` reserva o slug e regista o link num stream, e um consumidor projecta essa fila em `links`. Ver [Da fila para o MySQL](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/der#da-fila-para-o-mysql).
- A leitura de `/r/{slug}` consulta a cache, depois as entradas pendentes do stream e, em último recurso, o MySQL. O consumidor remove do stream cada entrada confirmada.

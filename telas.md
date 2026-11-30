# Telas e superfícies da aplicação

Este documento descreve o que cada tela precisa mostrar, o que o utilizador pode
fazer nela e como se navega para as restantes. Não é um guia visual: cores,
tipografia e componentes concretos pertencem ao sistema de design. O foco está
em conteúdo, interacção, dados e navegação.

## Como ler

- **Tela** é uma rota que devolve uma página completa.
- **Superfície** é um fragmento devolvido por HTMX e inserido dentro de uma tela.
- **Estado do produto:** a especificação abaixo é a interface-alvo. Hoje só existe
  a landing e a autenticação ainda não está instalada; ver
  [fluxo 01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao).
- **Autenticação:** as telas de sessão seguem o comportamento do Laravel Breeze,
  mas fazem parte do produto e precisam da mesma identidade visual do resto.

## Inventário

| # | Tela ou superfície | Rota | Acesso | Tipo |
|---|---|---|---|---|
| 1 | Landing | `GET /` | público | página |
| 2 | Login | `GET/POST /login` | `guest` | página |
| 3 | Cadastro | `GET/POST /register` | `guest` | página |
| 4 | Recuperar senha | `GET/POST /forgot-password` | `guest` | página |
| 5 | Redefinir senha | `GET/POST /reset-password/{token}` | `guest` | página |
| 6 | Dashboard | `GET /dashboard` | `auth` | página |
| 7 | Lista de links | `GET /links` | `auth` | superfície |
| 8 | Card de link | `POST /links`, `PUT /links/{id}` | `auth` | superfície |
| 9 | Edição de link | `GET /links/{id}/edit` | `auth` | superfície |
| 10 | Confirmação de exclusão | interacção no dashboard | `auth` | modal |
| 11 | Estatísticas do link | `GET /links/{id}/stats` | `auth` | superfície |
| 12 | Link inexistente | erro 404 | público | página de erro |
| 13 | Link expirado | erro 410 | público | página de erro |
| 14 | Acesso negado | erro 403 | `auth` | página de erro |

`POST /logout` não tem tela: é uma acção do menu do utilizador. `GET /r/{slug}`
também não tem tela própria: redirecciona para o destino ou cai numa das páginas
de erro 12 e 13.

## Mapa de navegação

```mermaid
flowchart LR
    A["/ — Landing"] --> B["/login"]
    A --> C["/register"]
    B --> C
    C --> B
    B --> D["/dashboard"]
    C --> D
    B --> E["/forgot-password"]
    E --> F["/reset-password/{token}"]
    F --> B
    D --> G["Lista + card + estatísticas<br/>(HTMX)"]
    D --> H["Editar / excluir<br/>(modal)"]
    D --> I["/r/{slug}<br/>nova aba"]
    D --> J["POST /logout"]
    J --> A
    I --> K["Destino externo"]
    I --> L["404 / 410"]
```

O dashboard é a única tela autenticada de trabalho. Edição, estatísticas e
exclusão não são páginas separadas: são superfícies abertas sobre a lista, para
não perder o contexto de busca ou paginação.

## Estrutura comum

### Cabeçalho público

Aparece na landing e nas telas de autenticação:

- marca clicável para `/`;
- ligação para login e cadastro;
- alternador de tema claro/escuro;
- no mobile, menu compacto.

### App shell autenticado

Aparece no dashboard e nas páginas de erro autenticadas:

- marca para `/dashboard`;
- ligações para dashboard e links;
- pesquisa global? **Não** na primeira versão: a busca pertence à lista de links;
- menu do utilizador com e-mail, link para dashboard e `POST /logout`;
- alternador de tema;
- no mobile, menu em gaveta ou barra inferior com dashboard, links e conta.

### Feedback transversal

- Mensagens de sucesso em toast, com `role="status"` e duração suficiente para
  leitura.
- Erros de formulário junto ao campo e um resumo no topo do formulário.
- Erros de rede ou servidor em faixa persistente com botão **Tentar novamente**.
- Nunca comunicar estado só por cor: juntar texto, ícone e `aria-label`.
- Operações destrutivas pedem confirmação e mostram estado de carregamento.

## 1. Landing

**Objectivo:** explicar o produto em poucos segundos e encaminhar para login ou
cadastro. Quem já tem sessão é redireccionado para `/dashboard`.

### Conteúdo

- Hero com proposta de valor, exemplo de URL curta e dois CTAs: **Criar conta** e
  **Entrar**.
- Bloco de benefícios: links curtos, expiração, estatísticas e cache/velocidade.
- Exemplo visual de um link curto e do seu painel, sem dados reais.
- Rodapé com marca, ano e ligações para login/cadastro.

### Elementos interactivos

- CTA primário para `/register`.
- CTA secundário para `/login`.
- Alternador de tema.
- Marca clicável para `/`.

### Visualização de dados

Não mostra dados do utilizador. O exemplo do painel é ilustrativo e deve estar
marcado como demonstração; nunca misturar com métricas reais.

### Navegação

- Entrada: URL pública, campanha ou link partilhado.
- Saída: `/login`, `/register`; `/dashboard` se já autenticado.
- Não há menu de aplicação nesta tela.

## 2. Login

**Objectivo:** iniciar sessão e voltar ao ponto de entrada ou ao dashboard.

### Conteúdo e interacção

- Campos **E-mail** e **Senha**, ambos obrigatórios.
- Botão **Entrar** com estado de carregamento e bloqueio durante o pedido.
- **Mostrar/ocultar senha**.
- Ligação **Esqueci a minha senha** para `/forgot-password`.
- Ligação **Criar conta** para `/register`.
- Erro genérico para credenciais inválidas, sem revelar se o e-mail existe.
- Erros de validação inline e resumo no topo.

### Dados

Não apresenta métricas. Pode mostrar o e-mail previamente preenchido depois de um
erro de validação; a senha nunca é reposta.

### Navegação

- Entrada: landing, link directo, redireccionamento de rota protegida.
- Saída: `/dashboard` em sucesso; `/forgot-password`; `/register`; `/`.
- Utilizador autenticado que abra `/login` é enviado para `/dashboard`.

## 3. Cadastro

**Objectivo:** criar conta e entrar imediatamente na aplicação.

### Conteúdo e interacção

- Campos **Nome**, **E-mail**, **Senha** e **Confirmar senha**.
- Botão **Criar conta** com estado de carregamento.
- Mostrar/ocultar senha nos dois campos.
- Requisitos de senha visíveis antes da submissão.
- Ligação **Já tenho conta** para `/login`.
- Erros inline por campo; foco no primeiro campo inválido.

### Dados

Não apresenta métricas. Depois do cadastro, o utilizador entra no dashboard vazio,
com o estado vazio da lista.

### Navegação

- Entrada: landing ou login.
- Saída: `/dashboard`; `/login`; `/`.

## 4. Recuperar senha

**Objectivo:** pedir o e-mail de recuperação sem revelar se a conta existe.

### Conteúdo e interacção

- Campo **E-mail**.
- Botão **Enviar link de recuperação**.
- Mensagem de sucesso genérica: se o e-mail existir, receberá um link.
- Ligação **Voltar ao login**.

### Dados

Nenhuma métrica. O estado de sucesso não confirma a existência da conta.

### Navegação

- Entrada: `/login`.
- Saída: `/login`; o link do e-mail abre `/reset-password/{token}`.

## 5. Redefinir senha

**Objectivo:** definir uma nova senha a partir do link recebido.

### Conteúdo e interacção

- E-mail (pré-preenchido ou somente leitura, conforme o token).
- **Nova senha** e **Confirmar nova senha**.
- Botão **Redefinir senha** com estado de carregamento.
- Erros para token inválido/expirado, com ligação para pedir novo link.
- Mostrar/ocultar senha.

### Dados

Nenhuma métrica. Mostra apenas o estado do token.

### Navegação

- Entrada: link do e-mail.
- Saída: `/login` em sucesso; `/forgot-password` se o token falhar.

## 6. Dashboard

**Objectivo:** ser a página de trabalho do utilizador: criar, encontrar, gerir e
acompanhar links.

### Layout

- App shell autenticado.
- Cabeçalho da página com título, pequena descrição e botão **Novo link** em
  mobile.
- Faixa de indicadores no topo.
- Duas colunas em desktop:
  - coluna esquerda: formulário de criação, fixo ou sticky;
  - coluna direita: busca, filtros, lista e paginação.
- Em mobile: uma coluna, com o formulário recolhido atrás de **Novo link**.

### Indicadores

Quatro cartões, calculados a partir dos links do utilizador:

| Indicador | Definição | Interacção |
|---|---|---|
| Links totais | Todas as linhas não apagadas | Clicar aplica filtro **Todos** |
| Links ativos | `expires_at` nulo ou futuro | Clicar aplica filtro **Ativos** |
| Links expirados | `expires_at` no passado | Clicar aplica filtro **Expirados** |
| Cliques totais | Soma dos cliques dos links do utilizador | Sem filtro; liga às estatísticas por link |

Cada cartão mostra valor, rótulo, ícone e, quando aplicável, uma variação
opcional (por exemplo, cliques nos últimos 7 dias). A variação não deve ser
inventada se o backend não a fornecer.

### Formulário de criação

- **URL de destino**: obrigatório, `http` ou `https`; placeholder com exemplo.
- **Expirar em**: opcional; data/hora ou atalhos **Nunca**, **1 dia**, **7 dias**,
  **30 dias**.
- Botão **Encurtar** com estado de carregamento.
- Limpar formulário depois do sucesso e devolver foco ao primeiro campo.
- Erros inline; URL inválida não deve perder o valor escrito.

### Busca, filtros e ordenação

- Campo de busca com debounce de 300 ms e evento `search` para limpar.
- Filtro por estado: **Todos**, **Ativos**, **Expirados**.
- Ordenação: **Mais recentes** (padrão), **Mais antigos**, **Mais clicados**.
- Contador de resultados: “12 links”.
- Botão **Limpar filtros**, visível quando há busca ou filtro ativo.
- A URL deve reflectir `q`, `status`, `sort` e `page`, para voltar/partilhar o
  estado.

### Lista

- Cartões em desktop e lista compacta em mobile.
- Paginação numerada com anterior/próxima, página actual e total.
- Ao mudar busca, filtro ou página, apenas a lista é substituída; o formulário e
  os indicadores não devem saltar.
- Estado vazio inicial: explicação curta e CTA para criar o primeiro link.
- Estado vazio filtrado: “Nenhum link corresponde” com **Limpar filtros**.

### Navegação

- Entrada: login/cadastro, marca, menu autenticado.
- Saída: `/r/{slug}` em nova aba, edição, estatísticas, exclusão, logout.
- Não há navegação para uma página de detalhe: as acções abrem superfícies sobre
  a própria lista.

### HTMX

- `GET /links` devolve a lista, não a página inteira.
- Busca, filtros, ordenação e paginação usam `hx-get="/links"`, alvo
  `#links-list`, com indicador de carregamento.
- A resposta pode incluir indicadores actualizados via `hx-swap-oob`.
- `hx-push-url="true"` preserva o estado no histórico do navegador.
- Durante um pedido, a lista mantém a altura mínima para evitar saltos.

## 7. Lista de links (superfície)

**Objectivo:** representar o resultado de `/links` sem recarregar o dashboard.

### Conteúdo

- Cabeçalho com contador de resultados e estado dos filtros.
- Grelha/lista de cards.
- Paginação.
- Estado vazio, carregamento e erro.

### Interacção

- Cards e paginação substituem apenas `#links-list`.
- Scroll para o topo da lista ao mudar de página/filtro, não para o topo da página.
- Foco permanece no controlo que originou o pedido quando possível.

## 8. Card de link (superfície)

**Objectivo:** dar acesso rápido ao link e às acções principais.

### Conteúdo

- URL curta completa (`/r/{slug}`), com botão **Copiar**.
- URL de destino truncada, com tooltip ou título completo.
- Estado: **Ativo**, **Expirado** ou **A processar**.
- Data de criação e data de expiração (ou “Sem expiração”).
- Total de cliques, quando o `id` já existe.
- Minigráfico dos últimos 7 dias, quando disponível; caso contrário, omitir.
- Acções: **Abrir**, **Copiar**, **Editar**, **Estatísticas**, **Excluir**.

### Interacção

- **Abrir** abre `/r/{slug}` em nova aba (`rel="noopener noreferrer"`).
- **Copiar** usa a Clipboard API, com fallback para seleccionar o texto; confirma
  com toast e `aria-live`.
- **Editar** abre o modal de edição.
- **Estatísticas** abre/fecha o painel de estatísticas.
- **Excluir** abre a confirmação.
- O card inteiro não deve ser clicável se contiver botões: evitar conflito entre
  abrir o link e clicar numa acção.

### Estado “A processar”

A criação é assíncrona. O card devolvido por `POST /links` ainda não tem `id`:

- mostra o slug e permite **Abrir** e **Copiar**;
- **Editar**, **Estatísticas** e **Excluir** ficam desactivados com explicação;
- é substituído pelo card completo quando o consumidor projeta a linha;
- enquanto isso, um indicador discreto “A processar” evita a impressão de que o
  link falhou.

### Erros

- Falha ao copiar: mostrar o campo/URL para selecção manual.
- Falha ao excluir: manter o card, fechar o estado de carregamento e mostrar erro.
- Link expirado: badge e acções de gestão continuam disponíveis; **Abrir** pode
  continuar a apontar para `/r/{slug}` para mostrar o 410.

## 9. Edição de link (modal/superfície)

**Objectivo:** editar URL e expiração sem perder o contexto da lista.

### Conteúdo

- Título **Editar link** e slug em texto.
- Campo **URL de destino** com valor actual.
- Campo **Expirar em** com valor actual; checkbox/atalho **Sem expiração**.
- Botões **Guardar** e **Cancelar**.
- Erros inline; estado de carregamento no botão Guardar.

### Interacção

- Abre por `GET /links/{id}/edit` dentro de `<dialog>` ou painel lateral.
- `Esc` e **Cancelar** fecham sem alterar.
- `PUT /links/{id}` devolve o card actualizado; o modal fecha e o card é
  substituído.
- Foco entra no primeiro campo ao abrir e volta ao botão **Editar** ao fechar.
- Alterações não guardadas pedem confirmação ao fechar, se houver diferenças.

### Navegação

Não muda de página. A URL do dashboard pode receber um estado de modal para
permitir voltar/partilhar, mas o fecho deve limpar esse estado.

## 10. Confirmação de exclusão (modal)

**Objectivo:** impedir exclusões acidentais e explicar o efeito.

### Conteúdo

- Título **Excluir link?**
- Slug e destino em destaque.
- Texto: o link deixa de responder e as estatísticas deixam de estar disponíveis.
- Botões **Cancelar** (primário seguro) e **Excluir** (destrutivo).
- Estado de carregamento no botão Excluir.

### Interacção

- Abre a partir do card; foco no botão Cancelar.
- `Esc` cancela.
- `DELETE /links/{id}` remove o card com animação curta e actualiza os
  indicadores.
- A resposta deve permitir o swap do card: usar `200` com corpo vazio ou um
  evento HTMX; `204 No Content` não dispara swap por omissão.
- Em erro, manter o modal ou reabri-lo com mensagem e botão **Tentar novamente**.

## 11. Estatísticas do link (superfície)

**Objectivo:** mostrar total e evolução diária dos cliques de um link.

### Conteúdo

- Total de cliques.
- Série diária dos últimos 7, 30 ou 90 dias, conforme selector.
- Data do primeiro e do último clique.
- Estado vazio: **Ainda não há cliques neste link.**
- Tabela acessível com data e total, alternativa ao gráfico.

### Visualização

- Gráfico de barras ou linha em SVG/CSS, sem dependência de SPA.
- Eixo temporal legível, sem sobrepor rótulos em mobile; agregar por dia.
- Tooltip com data e valor no hover/foco.
- Cores com contraste suficiente nos temas claro e escuro.
- Não usar o gráfico como única fonte: disponibilizar resumo textual e tabela.

### Interacção

- Abre ao clicar em **Estatísticas**; fecha com o mesmo botão, `Esc` ou botão
  **Fechar**.
- Selector de intervalo (7/30/90 dias) recarrega apenas o painel.
- Polling a cada 30 s enquanto o painel estiver aberto; parar quando fecha.
- `GET /links/{id}/stats` devolve o fragmento; inclui indicador de actualização.

### Navegação

Não muda de página. O painel aparece abaixo do card ou em drawer em mobile.

## 12. Link inexistente (404)

**Objectivo:** informar que o slug não existe, sem revelar informação interna.

### Conteúdo

- Marca.
- Título **Link não encontrado**.
- Texto curto: o link pode ter sido removido ou o endereço está incompleto.
- CTA **Criar um link** para `/` ou `/register`; **Ir para o início**.

### Navegação

- Entrada: `/r/{slug}` inexistente ou apagado.
- Saída: `/`, `/login`, `/register`.

## 13. Link expirado (410)

**Objectivo:** distinguir expiração de inexistência e oferecer caminho de volta.

### Conteúdo

- Marca.
- Título **Este link expirou**.
- Data de expiração, se conhecida.
- CTA **Criar um link** e **Ir para o início**.

### Navegação

- Entrada: `/r/{slug}` com `expires_at` no passado.
- Saída: `/`, `/register`, `/login`.

## 14. Acesso negado (403)

**Objectivo:** cobrir tentativas de editar, excluir ou ver estatísticas de um link
de outro utilizador.

### Conteúdo

- Título **Sem permissão**.
- Texto genérico, sem confirmar a existência do link.
- CTA **Voltar ao dashboard**.

### Navegação

- Entrada: rota autenticada com `LinkPolicy` negativa.
- Saída: `/dashboard`, `/links`.

## Contratos HTMX

| Pedido | Devolve | Alvo | Efeito |
|---|---|---|---|
| `GET /links?q=&status=&sort=&page=` | Lista de cards | `#links-list` | Substitui lista e paginação; pode actualizar indicadores por OOB |
| `POST /links` | Card | `#links-list` | Insere no topo; limpa formulário; actualiza indicadores |
| `GET /links/{id}/edit` | Formulário | `#modal-root` | Abre modal |
| `PUT /links/{id}` | Card actualizado | `#link-{id}` | Substitui card e fecha modal |
| `DELETE /links/{id}` | Corpo vazio/evento | `#link-{id}` | Remove card, fecha modal, actualiza indicadores |
| `GET /links/{id}/stats?range=30` | Painel | `#stats-{id}` | Renderiza/actualiza estatísticas |

Todos os pedidos HTMX levam o token CSRF e tratam `401`, `403`, `419`, `422` e
`500` com uma mensagem visível. Uma resposta `422` devolve o formulário com erros,
não uma página de erro.

## Critérios transversais

- **Responsivo:** uma coluna em mobile, duas no dashboard em desktop; acções
  destrutivas nunca escondidas apenas em hover.
- **Teclado:** todos os controlos alcançáveis; diálogos com foco preso e `Esc`;
  foco devolvido ao elemento de origem.
- **Leitores de ecrã:** `label` explícito, `aria-describedby` para erros,
  `aria-live` para toasts e resultados assíncronos.
- **Dados:** cada gráfico tem resumo textual e tabela; estados vazios explicam o
  que fazer.
- **Performance percebida:** skeletons na lista e nos indicadores; não bloquear a
  página inteira por causa de um painel.
- **Consistência:** a URL curta é sempre apresentada com `scheme` e domínio
  completos; o slug sozinho só aparece quando o contexto já o identifica.

## Fora do âmbito da primeira versão

- Perfil e alteração de dados da conta.
- Verificação de e-mail e confirmação de password.
- Links personalizados, QR codes, importação/exportação e acções em massa.
- Equipas, permissões partilhadas e domínios personalizados.
- Aplicação móvel nativa.

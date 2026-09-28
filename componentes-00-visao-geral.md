# Componentes

Cada tipo de componente que existe hoje no código, e o que ficou de fora porque ainda
não existe. Uma página por tipo, e o critério é estreito de propósito: **o que está
numa página existe e pode-se ler no código**. Nada aqui descreve o que está por
escrever.

O desenho do que ainda não foi implementado está nos [fluxos](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-00-visao-geral),
e as decisões que o sustentam em `docs/decisoes.md`. Estas páginas não duplicam nem
um nem outro.

## O que tem página

| Componente | Onde está | Página |
|---|---|---|
| Modelos | `app/Models/` | [Modelos](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-01-models) |
| Serviços | `app/Services/` | [Serviços](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-02-services) |
| DTOs | `app/DTOs/` | [DTOs](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-03-dtos) |
| Excepções | `app/Exceptions/` | [Excepções](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-04-exceptions) |
| Redis Function | `docker/redis/` | [Redis Function](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-05-redis-function) |

## O que não tem página, e porquê

A pergunta «e os controllers?» é a primeira a que estas páginas dão resposta, por
isso a lista está aqui em vez de o leitor a descobrir por ausência.

| Componente | Existe? | Porquê não tem página |
|---|---|---|
| Controllers | Só `app/Http/Controllers/Controller.php` | É a classe abstracta que o Laravel gera, por tocar. Não há um controller próprio. |
| Providers | `app/Providers/AppServiceProvider.php` | Também por tocar: `register()` e `boot()` vazios. |
| Rotas | `routes/web.php`, `routes/console.php` | Só a rota de boas-vindas e o comando `inspire`, ambos do esqueleto. |
| Vistas | `resources/views/welcome.blade.php` | A vista do esqueleto. |
| Jobs | Não | Não existe `app/Jobs/`. O `RegisterClick` está descrito no [fluxo 04](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-04-registrar-clique). |
| Políticas | Não | Não existe `app/Policies/`. A verificação de posse é a lacuna registada em `docs/decisoes.md`. |
| Pedidos (`*Request`) | Não | Não existe `app/Http/Requests/`. A convenção está decidida em `docs/decisoes.md` e ainda não há nenhuma classe. |
| Comandos (`*Command`) | Não | Não existe nenhum. A convenção está decidida, nenhuma classe a segue. |
| Middleware | Não | `app/Http/` só tem `Controllers/`, e o `withMiddleware()` de `bootstrap/app.php` está vazio. |
| Autenticação | Não | O Breeze não está instalado: não há `routes/auth.php`, nem views de login. Ver [Modelos](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-01-models). |

Uma página por componente que não existe seria uma página de intenções, e é para
isso que os fluxos servem.

## Como ler isto

- Cada página começa pelo que existe, com caminhos e assinaturas reais.
- As decisões que o componente obedece estão em `docs/decisoes.md`, e a página
  diz quais — sem as repetir.
- O comportamento entre componentes está nos fluxos, e a página diz qual fluxo.

[Voltar ao índice](https://github.com/SamuelPatrickMeneses/encurta_link/wiki)

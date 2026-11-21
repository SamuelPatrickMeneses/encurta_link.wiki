# Excepções

`app/Exceptions/` tem duas excepções, e as duas são `final extends RuntimeException`.
Nenhuma das duas é globalizada, nenhuma é renderizada: são erros de domínio que o
serviço levanta e que a camada acima decide o que significam.

## `LinkExpired`

Levantada quando o slug existe mas o prazo já passou.

```php
LinkExpired::forSlug(string $slug, ?CarbonInterface $expiresAt): self
```

Aceita `null` no prazo porque a excepção também cobre o caso em que a linha foi
apagada depois de a cache a ter declarado expirada — aí não há data para dar. A
mensagem baixa para `O link "abc" expirou.` sem ela, e com ela vai em ISO 8601:

```
O link "abc" expirou em 2026-09-30T14:00:00+00:00.
```

## `LinkNotFound`

Levantada quando o slug não resolve. Tem duas fábricas porque há dois pontos de
falha distintos, e a mensagem diz qual foi:

```php
LinkNotFound::forSlug(string $slug): self   // O link não existe
LinkNotFound::forId(int $linkId): self      // O id não resolve para uma linha
```

A distinção não é cosmética. `forSlug()` é o que o redireccionamento público
devolve — um 404 honesto. `forId()` é o que `delete()` levanta, e significa outra
coisa: a linha foi apagada entre a autorização e a escrita, o que é uma condição de
concorrência e não um 404.

## Quem as levanta

Só o `LinkService`:

| Excepção | Origem |
|---|---|
| `LinkExpired` | `findBySlug()`, a partir da cache, do stream pendente ou do MySQL |
| `LinkNotFound::forSlug()` | `findBySlug()`, quando a cache, o stream e o MySQL não resolvem |
| `LinkNotFound::forId()` | `delete()`, quando o id não resolve |

## Quem as apanha

**Ninguém. Ainda não.**

Não há um controller, não há uma rota, não há um handler. A excepção chega ao topo da
pilha e sai como erro 500. O que um `GET /r/{slug}` devolva hoje — 404, 410, ou
qualquer coisa — está descrito no [fluxo 03](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-03-redirecionamento), mas
não está escrito em código.

Isto é a lacuna mais visível do projecto: as excepções existem, são específicas, e
são exactamente as que o redireccionamento precisa. Falta só o sítio onde se decide
o que cada uma quer dizer em HTTP.

Ver também: [Serviços](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-02-services) · [Visão geral](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)

[Voltar ao índice](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)

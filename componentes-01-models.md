# Modelos

`app/Models/` tem dois modelos. Um é o do domínio; o outro é o do esqueleto do
framework e não tem regra de negócio nenhuma.

## `App\Models\Link`

O link encurtado. É o único modelo da aplicação com comportamento próprio.

| Propriedade | Tipo | Nota |
|---|---|---|
| `id` | `int` | Nunca anulável — no MySQL é sempre |
| `slug` | `string` | Identificador público, `[0-9A-Za-z]{4,10}`, sensível à caixa |
| `original_url` | `string` | O destino. A coluna chama-se `original_url`, não `url` |
| `user_id` | `int\|null` | Nulo para um link anónimo |
| `expires_at` | `CarbonImmutable\|null` | Nulo significa que o link não expira |
| `deleted_at` | `CarbonImmutable\|null` | Soft delete; nulo significa ativo |

O modelo usa `SoftDeletes`. `Link::query()->find()` e `listForUser()` ignoram as
linhas apagadas; `Link::withTrashed()` continua a vê-las. O índice único de `slug`
abrange a linha apagada, o que impede o consumidor do stream de a ressuscitar.

### `#[Fillable]`

```php
#[Fillable(['slug', 'original_url', 'user_id', 'expires_at'])]
```

O `id` e as timestamps ficam de fora de propósito: assim nenhum formulário os escreve
por acidente. A lista em vez de `$fillable` segue o estilo de atributos do Laravel 13.

### `casts()`

Uma conversão só: `expires_at` para `datetime`. O `slug` e o `original_url` ficam
texto, que é o que são.

### `isExpired()`

```php
return $this->expires_at !== null && $this->expires_at->isPast();
```

Devolve `true` só quando há prazo **e** o prazo passou. Um link sem prazo nunca está
expirado — que é a diferença entre «não expira» e «já expirou». O mesmo raciocínio
está em [`LinkDTO`](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-03-dtos#appdtoslinkdto).

### `user()`

`BelongsTo` para `App\Models\User`.

A relação inversa não existe: `User` não tem `links()`. Por isso a listagem do
dashboard não passa por uma relação — `LinkService::listForUser()` filtra por
`user_id` directamente.

### O que este modelo não tem

Não declara atributos escondidos. `User` declara; `Link` não. A forma de expor um link
sem vazar o `user_id` de outro utilizador está em `docs/decisoes.md`.

## `App\Models\User`

O modelo do esqueleto do Laravel, com os atributos do Laravel 13. Sem lógica própria.

```php
#[Fillable(['name', 'email', 'password'])]
#[Hidden(['password', 'remember_token'])]
```

Estende `Illuminate\Foundation\Auth\User`, que já traz `Authenticatable`,
`Authorizable`, `CanResetPassword` e `MustVerifyEmail`; `HasFactory` e `Notifiable` são
os dois `use` que o modelo acrescenta. `casts()` converte `email_verified_at` para
`datetime` e `password` para `hashed` — a segunda é o que dispensa hashear à mão em
qualquer lado.

É o **único** modelo que esconde atributos, e por isso é a referência de como se faz:
o `#[Hidden]` do framework, em vez de filtrar campo a campo na vista. `Link` ainda
não declara nenhum.

> **O Breeze não está instalado.** Não está no `composer.json`, nem no `composer.lock`,
> nem no `vendor/`, e não há `routes/auth.php` — logo, também não há `/register` nem
> `/login`. O que o `User` é hoje é o esqueleto do framework. O
> [fluxo 01](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/fluxos-01-autenticacao) descreve a autenticação como foi pensada,
> não como está.

Ver também: [Serviços](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-02-services) · [DTOs](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-03-dtos)

[Voltar ao índice](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)

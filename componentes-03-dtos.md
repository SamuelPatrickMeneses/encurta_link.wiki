# DTOs

`app/DTOs/` tem dois objectos de transferência, e cada um existe por uma razão
muito específica: um representa um link resolvido sem `id`; o outro representa
uma entrada válida do stream.

## `App\DTOs\LinkDTO`

```php
final readonly class LinkDTO
{
    public function __construct(
        public string $slug,
        public string $url,
        public ?CarbonImmutable $expiresAt,
    ) {
    }

    public function isExpired(): bool
    {
        return $this->expiresAt !== null && $this->expiresAt->isPast();
    }
}
```

`final readonly`, três propriedades promovidas, construtor público e mais nada. Sem
Eloquent, sem relações, sem `id`.

### Porque é que existe

A função Redis escreve a entrada de cache **no momento da criação**, antes de a linha
existir. Nesse intervalo o slug já responde e ainda não há `id` para dar.

Havia duas saídas:

| Saída | Custo |
|---|---|
| Tornar `Link::$id` anulável | Afrouxa a entidade inteira por causa de uma janela de milissegundos. Todo o resto do código passa a ter de lidar com `int\|null`. |
| Um tipo sem `id` | Custa 34 linhas, e a ausência de `id` passa a significar alguma coisa. |

Escolheu-se a segunda. É por isso que `LinkDTO` não tem `id`: **a ausência do `id` é
o dado**. Ela diz que a criação está em voo.

### Quando é que sai

`LinkService::findBySlug()` devolve `Link|LinkDTO`:

- a cache traz `id` → `Link`, reidratado com `newFromBuilder()`
- a cache traz o `{url, exp}` que a função escreveu e nada mais → `LinkDTO`
- a cache falha e o stream tem uma entrada pendente → `LinkDTO` a partir do stream
- nada na cache nem no stream → consulta ao MySQL, que devolve sempre `Link`

Fora dessa janela o DTO não substitui a entidade. E `exists()` é verdadeiro no
`Link` reidratado porque um `id` guardado na cache implica linha criada: quem o
acrescenta é a leitura ao MySQL, depois da inserção.

### `isExpired()`

Idêntico ao do modelo, e pela mesma razão: nulos não estão expirados. É o que permite
a `findBySlug()` tratar os dois tipos com o mesmo código, sem repetir a regra.

## `App\DTOs\LinkStreamEntry`

Representa uma entrada já validada do stream `encurtador:fila`: `slug`, `url`,
`userId` e `expiresAt`. `LinkStreamEntry::fromFields()` concentra as regras que
antes estavam dentro do consumidor — formato do slug, URL não vazia, utilizador
numérico e `exp` como timestamp — para a projeção e a leitura de emergência não
divergirem.

O campo `usuario` vazio do stream converte-se em `userId = null`; o `exp` ausente
converte-se em `expiresAt = null`, que significa link permanente. Uma entrada
inválida devolve `null` e é ignorada pelo leitor ou registada em log pelo
consumidor.

Ver também: [Modelos](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-01-models) · [Serviços](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-02-services)

[Voltar ao índice](https://github.com/SamuelPatrickMeneses/encurta_link/wiki/componentes-00-visao-geral)

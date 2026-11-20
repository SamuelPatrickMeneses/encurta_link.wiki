# GitFlow

Convenção de branches e releases do EncurtaLink, adotada em 2026-11-20. Vale para
todo o trabalho a partir dessa data. As convenções de mensagem de commit e de Pull
Request continuam em `AGENTS.md` e não são repetidas aqui.

## Ramos permanentes

| Ramo | Papel | Recebe commits diretos? |
|---|---|---|
| `main` | Código em produção. Cada commit aqui tem uma tag `vX.Y.Z` | Nunca |
| `develop` | Integração contínua do próximo release | Nunca |

`main` e `develop` só avançam por Pull Request aprovado e com CI verde.

## Ramos temporários

| Ramo | Nasce de | Integra em | Quando encerra |
|---|---|---|---|
| `feature/<issue>-<slug>` | `develop` | `develop` | Após o merge |
| `release/<versao>` | `develop` | `main` (e volta para `develop`) | Após a tag e o back-merge |
| `hotfix/<versao>` | `main` | `main` (e volta para `develop`) | Após a tag e o back-merge |

Regras de nomenclatura:

- `feature/12-stream-consumer` — número da issue e slug em kebab-case, minúsculo.
- `release/1.2.0` — a versão que será tagueada, sem o prefixo `v`.
- `hotfix/1.2.1` — sempre um incremento de patch.
- Sem espaços, acentos ou maiúsculas.

Correções que não são urgentes em produção entram como `feature/` a partir de
`develop`, com o tipo de commit `fix`. `hotfix/` existe só para o que precisa sair
de `main` imediatamente.

## Fluxo

```text
main ─────────────●────────────────────────●──────────▶
                  │                        ▲
        hotfix/1.2.1                       │ merge + tag
                  └────────────────────────┘
                  │
develop ──●───────┴────●────────●──────────●──────────▶
          │            ▲        ▲          ▲
   feature/12 ─────────┘        │          │
   feature/13 ──────────────────┘          │
                                release/1.3.0
```

1. **Feature:** `git switch develop && git switch -c feature/12-stream-consumer`.
   Commits pequenos, cada um seguindo a convenção YAML de `AGENTS.md`.
2. **Pull Request:** `feature/*` → `develop`, com `Closes #12` no corpo.
3. **Release:** quando `develop` estiver estável,
   `git switch -c release/1.3.0 develop`. Apenas correções e ajustes de versão;
   nenhuma funcionalidade nova. PR para `main`.
4. **Tag:** após o merge em `main`, criar tag anotada
   `git tag -a v1.3.0 -m "v1.3.0"` e publicá-la com `git push origin v1.3.0`.
5. **Back-merge:** `main` → `develop` sempre, para que as correções da release e
   do hotfix não se percam no próximo ciclo.
6. **Hotfix:** `git switch -c hotfix/1.3.1 main`, PR para `main`, tag `v1.3.1`,
   back-merge para `develop`.

## Merges

- `feature/*` → `develop`: merge com `--no-ff`, para o histórico mostrar onde a
  funcionalidade começou e terminou. O commit de merge usa
  `chore: merge feature/<issue>-<slug> into develop`.
- `release/*` e `hotfix/*` → `main`: `--no-ff`, commit de merge
  `chore: merge release/<versao> into main` ou
  `chore: merge hotfix/<versao> into main`.
- Nunca `rebase` ou `force-push` em `main` e `develop`.
- O título de um squash merge, quando usado, segue `<tipo>: <descricao>` e o corpo
  segue a convenção YAML.

## Versionamento

SemVer `MAJOR.MINOR.PATCH`, com tags anotadas no formato `vX.Y.Z`:

| Mudança | Incremento |
|---|---|
| Funcionalidade nova compatível | `MINOR` |
| Correção compatível | `PATCH` |
| Mudança incompatível (rotas, contratos, schema) | `MAJOR` |

Antes de `1.0.0`, o projeto usa `0.MINOR.PATCH`. Uma tag só é criada em `main`.

## Integração contínua

O workflow `.github/workflows/ci.yml` deve correr em:

- `push` para `main`, `develop`, `release/**` e `hotfix/**`;
- todo `pull_request`, independentemente do ramo de destino.

O CI precisa ficar verde antes do merge. A atualização dos gatilhos faz parte da
migração descrita abaixo.

## Issues e Pull Requests

- Cada `feature/` referencia uma issue. Sem issue, abra-a antes do primeiro commit.
- O PR segue o template de `AGENTS.md`: origem, destino, `Closes #N`, descrição,
  arquivos modificados e como testar.
- PRs para `develop` não podem ser mesclados com CI vermelho.
- PRs para `main` só saem de `release/*` ou `hotfix/*`.

## Migração do modelo anterior

O repositório usava `master` e `temp`, com o trabalho inicial staged em `temp`.
A migração foi concluída em 2026-11-20, nesta ordem:

1. O trabalho inicial foi commitado e a documentação foi publicada no wiki.
2. `master` foi renomeado para `main`, que avançou por fast-forward até ao baseline.
3. `develop` foi criado a partir de `main`.
4. `temp` foi removido.
5. Os gatilhos do CI passaram a `main`, `develop`, `release/**` e `hotfix/**`.
6. `main` e `develop` foram publicados; `main` passou a ser o ramo padrão.
7. `origin/master` e `origin/temp` foram removidos.
8. `main` e `develop` foram protegidos: PR obrigatório, check
   `Estilo, análise estática e testes` verde, sem force-push e sem remoção do ramo.
   O administrador pode contornar a exigência de aprovação, porque o repositório
   tem um único mantenedor.

O estado publicado é, portanto, `main` e `develop`, ambos com o CI verde na
primeira execução.

## O que não muda

- Mensagens de commit YAML e em inglês (`AGENTS.md`).
- Template de Pull Request (`AGENTS.md`).
- `main` e `develop` nunca recebem commits diretos.
- Nenhum `git push`, `git merge` ou troca de ramo sem autorização.

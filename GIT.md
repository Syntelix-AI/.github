# Padrão Syntelix de git

Versão 1, 2026-12-07. Vale para todo repositório da organização Syntelix-AI, para pessoas e agentes de código. A regra do próprio repositório prevalece quando for mais restritiva.

## 1. Mensagem de commit

```
tipo(escopo): descrição no infinitivo (SYN-123)

Corpo opcional: o porquê e o que não é óbvio no diff.

Co-Authored-By: <agente> <e-mail que o harness indica>
```

- **Formato**: [Conventional Commits](https://www.conventionalcommits.org/pt-br/). Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`, `revert`. Os tipos ficam em inglês, como a convenção técnica.
- **Escopo**: opcional, minúsculo, o módulo ou a pasta (`caso`, `djen`, `agentes`).
- **Descrição**: português do Brasil, verbo no infinitivo, minúscula, sem ponto final. Até 72 caracteres de cabeçalho sem contar a issue.
- **Issue**: no fim, entre parênteses, quando houver: `(SYN-278)` para o Linear, `(#12)` para issue do GitHub.
- **Quebra de contrato**: `!` depois do tipo ou escopo (`feat(api)!:`) e rodapé `BREAKING CHANGE:`.
- **Corpo**: separado por linha em branco, diz o porquê.
- **Um tema por commit.** Ferramenta, formatação ampla e lógica de produto vão em commits e PRs separados.
- **Mensagens que o git escreve** (`Merge ...`, `Revert "..."`, `fixup!`) ficam como o git escreve.

## 2. Branch

- **Nome**: `tipo/slug` ou, com issue do Linear, `tipo/syn-123-slug`. Os tipos são os do commit. Slug em minúsculas, com hífens, sem acento, até uns 40 caracteres.
- **Branch criada pelo harness** (`claude/<nome>-<hash>`, `codex/...`, `cursor/...`): pode existir só no local. Antes do primeiro push, renomeie: `git branch -m feat/slug`.
- **Longa duração**: só `main`. Repositório com produção também tem `develop` e `staging`.
- **Bots** (Dependabot): o nome que o bot der.

## 3. Pull request

- **Título**: o cabeçalho do commit principal, no mesmo formato e com a issue.
- **Base**: o branch de integração. `develop` quando existe, senão `main`.
- **Corpo**: português do Brasil, pelo template do repositório. O esqueleto comum é o [template desta organização](.github/PULL_REQUEST_TEMPLATE.md): Resumo, Mudanças, Decisões, Como revisar, Verificação, Risco e fronteiras, Pendências e limites. Cada repositório troca a Verificação pelos próprios comandos.
- Curto onde se lê, completo onde se consulta: log e tabela longa vão em `<details>`.
- Mudança descrita por comportamento, não por arquivo.
- Sem segredo nem dado real de cliente.
- **PR de promoção**: `chore(release): promover develop para staging` e `chore(release): promover staging para main`.

## 4. Merge

- **Merge commit** (`gh pr merge --merge`) em todo PR. Preserva a fronteira e a ancestralidade de cada PR. Nada de squash nem rebase no merge.
- **Antes do merge**: checks verdes no HEAD e a revisão que o repositório exige.
- **Atualizar a branch**: merge da base na branch (`git merge origin/main`). Rebase só antes do primeiro push. Push forçado nunca em branch compartilhada.
- **PRs encadeados**: integrados na ordem das bases.
- **Depois do merge**: a branch remota é apagada.

## 5. Worktrees

- **Onde**: dentro do repositório, em `.claude/worktrees/<nome>` (o lugar do Claude Code), ou onde o Codex criar. Nunca em pasta irmã do repositório nem em cópia de pasta.
- **Ignorado no git**: `.claude/worktrees/` entra no `.gitignore` do repositório.
- **Nome**: o slug da branch.
- **Um escritor por arquivo**: duas sessões não editam os mesmos arquivos ao mesmo tempo.
- **Limpeza**: depois do merge, o agente lista os worktrees e as branches locais já integrados e sem mudança pendente (`git worktree list`, `git branch --merged`, `git status`) e pede aprovação humana em lote. Só então `git worktree remove` e `git branch -d`. Worktree com mudança não commitada não se apaga. Nada de `-D` ou `--force` sem olhar.

## 6. Coautoria de agentes

- Commit escrito por agente leva o trailer `Co-Authored-By` que o harness indica.
- O autor do commit é a pessoa que conduz a sessão. Ela responde por todo o diff, inclusive o gerado.
- `Claude-Session:` é aceito, não obrigatório.
- PR aberto por agente termina com a linha de geração do harness.

## 7. O que um agente pode fazer sozinho

| Pode sozinho | Pede o responsável humano, caso a caso |
|---|---|
| Criar branch e worktree | Merge ou promoção para `main` de repositório com produção ou público |
| Commit local | Deploy em produção |
| Push da própria branch de trabalho, com o nome explícito | Push forçado, push sem branch explícito, push de `HEAD` |
| Abrir PR para o branch de integração | Apagar branch ou worktree |
| Rodar os checks e corrigir o que ele mesmo quebrou | Mudar configuração do repositório (visibilidade, proteção, settings) |
| Merge em `develop` e `staging` com CI verde | Release e publicação de pacote |
| Merge na `main` de repositório privado sem produção, quando o próprio repositório autoriza | Qualquer coisa que a regra do repositório reservar ao humano |

## 8. Gate de formato

Repositório com `.agents/agentes.json` (setup agêntico da Syntelix) leva a regra `negar` que barra, no hook dos agentes, o `git commit -m` com cabeçalho fora do formato. Os outros podem usar um `commit-msg` em `.githooks/` para cobrir também commits humanos.

## Como os agentes encontram este padrão

O `AGENTS.md` ou o `CONTRIBUTING.md` de cada repositório traz um resumo e o link para este arquivo. Quando os dois divergirem, vale a regra mais restritiva e o repositório deve ser corrigido.

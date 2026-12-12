## O que muda

Resumo em duas frases: o que e por quê.

Spec: `specs/NNN-nome/` · Branch: `NNN-nome` · Tasks: T0xx, T0xx

<!-- A menor visão que mostra a ideia: pseudocódigo, árvore de chamadas, árvore de componentes/arquivos, Mermaid ou um diff do formato. Apague se o resumo basta. -->

## Evidência

- **Antes:** <teste falhando · saída · captura>
- **Depois:** <teste passando · saída · captura>

## Risco de merge

**Porta:** <mão dupla (reverte fácil) | mão única (migration destrutiva, remoção, contrato público alterado)>
**Raio de impacto:** <resumo do `code-review-graph detect-changes --brief`: chamadores, dependentes, testes afetados>

## Gates

- [ ] GATE A (revisão adversarial do plano) registrado no handoff.md
- [ ] GATE B: `check-traceability.ps1` verde localmente
- [ ] GATE C (revisão de código): findings critical/high resolvidos ou registrados como Q-IDs
- [ ] Testes verdes, incluindo as test tasks dos ACs · build limpo
- [ ] Nenhum segredo em arquivo alterado (só nomes de variáveis de ambiente)

## Backend

- [ ] Toda action passa por `ExecuteAsync`, `ExecuteWithSaveChangesAsync` ou `ExecuteWithTransactionAsync`.
- [ ] `[Permission]` com constante de `Permissions.cs`; chave nova também em `PermissionEnum` do app.
- [ ] Regras no `Validator`; `Request` sem DataAnnotations.
- [ ] Entidade nova herda `DefaultEntity`, implementa `IAuditable`, navegações com `[AuditIgnore]`.
- [ ] Migration com nome descritivo e `Down` funcional.
- [ ] Um teste de integração por action de escrita e por regra de autorização nova.
- [ ] Nenhum `Console.WriteLine`, nenhum `SaveChanges` fora do `UnityOfWork`.

## Frontend

- [ ] Textos no `translation.json`; nenhum literal em componente.
- [ ] Botão e coluna de ação sob `HasPermission`; rota sob `PermissionRouter`.
- [ ] Formulário com `ClassValidatorResolver` e `formHandleError`.
- [ ] Query key exportada e invalidada na mutation.
- [ ] Cores por token; nenhum hex em `.tsx`.
- [ ] Spec Playwright da tela; linha em `_visual.spec.ts` e captura anexada ao PR.
- [ ] Teste de componente (Vitest + happy-dom) do `.tsx` novo ou alterado, com o arquivo em `coverage.include` e 80% de linha.
- [ ] ESLint sem warnings.

## Pendências

<!-- Q-IDs abertos no handoff.md e achados medium/low registrados em audits/. Apague se não houver. -->

## Dívida

- [ ] Atalhos deliberados marcados com `// ponytail: <limite>, <caminho>`.
- [ ] Nada em `deprecated/`.

## Notas / riscos

-

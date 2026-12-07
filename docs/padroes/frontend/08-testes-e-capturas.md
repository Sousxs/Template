# Testes e capturas visuais

## Playwright com API mockada

A suíte E2E não precisa de API nem de banco. `e2e/fixtures/mock-api.ts` intercepta `**/api/**` com `page.route` e responde de um mapa `"GET /Produto" → corpo`. Rota sem mock devolve 404 e aparece na tela.

```ts
test('cria produto', async ({ page }) => {
    await seedSession(page, sessao);
    await mockApi(page, { ...routes, 'POST /Produto': { status: 201, body: novoProduto } });
    await page.goto('/produto/new');
    await page.getByLabel('Nome').fill('Cimento CP-II 50 kg');
    await page.getByRole('button', { name: 'Salvar' }).click();
    const body = await captureRequestBody(page, '/Produto');
    expect(body).toMatchObject({ nome: 'Cimento CP-II 50 kg' });
});
```

- `seedSession` grava sessão e permissões nos stores antes do primeiro script; pula o login.
- `captureRequestBody` devolve o corpo enviado: testa o contrato com a API sem a API.
- `expectNoSeriousA11y(page)` roda o axe e falha com violação `critical` ou `serious`. Uma chamada por página nova.
- Projetos: `desktop` (Chrome) e `mobile-360` (Pixel 5 em 360 px). Todo spec roda nos dois.

## O que testar

| Tipo | Obrigatório |
|---|---|
| E2E por feature | Listagem carrega com dados mockados; criar envia o corpo certo; erro 400 aparece no campo; sem permissão o botão não existe |
| Unit (Vitest) | Funções de `core/utils` e `core/query`; decorators de validação |
| Componente (Vitest + happy-dom) | Todo `.tsx` novo ou alterado em `src/app/`: renderiza, mostra o que recebe e chama os callbacks certos |
| Acessibilidade | `expectNoSeriousA11y` em cada página |

## Teste de componente

O Playwright não gera cobertura de linha, então tela e componente também têm teste no Vitest. O ambiente é o `happy-dom`, ligado por arquivo; o resto da suíte continua em `node`. Renderiza com o próprio `react-dom`, sem Testing Library e sem jsdom.

```ts
/** @vitest-environment happy-dom */
import { act, createElement } from 'react';
import { createRoot } from 'react-dom/client';

vi.mock('react-i18next', () => ({ useTranslation: () => ({ t: (chave: string) => chave }) }));

it('filtra pelo nome digitado', () => {
    (globalThis as { IS_REACT_ACT_ENVIRONMENT?: boolean }).IS_REACT_ACT_ENVIRONMENT = true;
    const host = document.body.appendChild(document.createElement('div'));
    const aoFiltrar = vi.fn();
    act(() => createRoot(host).render(createElement(ProdutoFilter, { aoFiltrar })));
    // preencher, clicar e conferir aoFiltrar com o corpo esperado
});
```

- Componente sem estado nem evento pode usar `renderToStaticMarkup` de `react-dom/server` e conferir o HTML.
- Hooks de dados (`useQuery`, services) entram como mock; o teste é da tela, não da API.
- Cada `.tsx` testado entra em `coverage.include` do `vitest.config.ts`, com limiar de 80% em linhas, funções, branches e statements. Arquivo fora da lista não conta, e a lista só cresce.
- `happy-dom` é a única dependência de teste a mais (`devDependencies`).

## Capturas visuais

`e2e/_visual.spec.ts` tira uma captura por tela em dois viewports, com os mesmos mocks, sem asserções. Saída em `visual-shots/d-*.png` (1280×800) e `visual-shots/m-*.png` (390×800), versionada. Serve para documento de aprovação, treinamento, revisão de layout e para ver o efeito de uma mudança de tema no pull request.

```sh
pnpm exec playwright test e2e/_visual.spec.ts --project=desktop
```

Cada teste fixa o próprio viewport e roda só no projeto `desktop`, para não gravar o mesmo arquivo duas vezes. Tela nova = uma linha na lista do `describe` e, se chamar rota nova, uma entrada no mapa de mocks.

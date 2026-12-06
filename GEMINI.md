# Contrato de arquitetura — ShapeInForma (antigo CorpoInteligente)

App fitness de prescrição de treino e dieta. **Frontend SPA estático** (React 18 + TypeScript + Vite).
O backend **não é Node**: é Supabase (Postgres + Auth + Edge Function `calculations` em Deno, outro repo/pasta).
Este repositório é o **sandbox do Google AI Studio** para agentes (AI Studio / Gemini CLI): leia este
documento inteiro antes de propor qualquer mudança. Nada daqui vai para produção sozinho.

## Como rodar
```bash
npm ci
npm run dev      # Vite
npm run build    # tsc -b && vite build
npm run preview
```

---

## 1. Stack FIXA (não atualizar, não trocar)

| Pacote | Versão obrigatória |
|---|---|
| react / react-dom | ^18.3.1 |
| vite | ^5.4.11 |
| @vitejs/plugin-react | ^4.3.4 |
| typescript | ^5.6.3 |
| jspdf | ^2.5.2 |
| html2canvas | ^1.4.1 |
| @supabase/supabase-js | ^2.119.0 |
| recharts | ^3.11.0 |
| react-calendar-heatmap | ^1.10.0 |
| react-timer-hook | ^4.0.9 |

Gerenciador: **npm** com `package-lock.json`. Proibido `bun.lock`, `yarn.lock`, `pnpm-lock.yaml`.
Permitido adicionar **apenas**: `vitest` (dev, testes de funções puras) e `lucide-react` (ícones com tree-shaking).

## 2. Proibido (bloqueia a entrega)

- **Runtime Node**: nada de `server.js`, `server.ts`, `express`, `dotenv`, `tsx`, nem `esbuild` explícito no `package.json`.
- **Chamada direta a modelo de IA no cliente**: nada de `@google/genai`, `GEMINI_API_KEY`, `API_KEY` de LLM no frontend. Toda IA passa pela Edge Function `calculations`.
- `metadata.json` declarando capacidade server-side (`MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API`).
- **Tailwind / autoprefixer / preflight**: o CSS é escrito à mão em `src/styles.css`. Não importar `tailwindcss`, não gerar utilitários, não substituir o CSS existente.
- **Reescrever o CSS** por estética: só acrescentar/ajustar regras exigidas pela mudança pedida.
- `motion` ou biblioteca de animação: animações com CSS transitions.
- Trocar paleta, tokens ou tema. Paleta **Grafite/Lime, dark-first**; contraste mínimo AA (4.5:1 texto, 3:1 UI). Tokens: `--bg`, `--surface`, `--border`, `--text`, `--muted`, `--accent`, `--accent-fg`, `--accent-ink`.
- **Criar, renomear ou remover ações da Edge Function** (`get_profile`, `save_new_calculation`, `generate_training`, `save_professional_lead`, …). O backend muda em outro repositório, com deploy próprio.
- **Mudar textos de posicionamento do produto** (headline, hero, CTAs, nome, “marketplace”) sem pedido explícito.
- Apagar `README.md`, `GEMINI.md` ou `.gitignore`; trocar o `.gitignore`.
- Commitar `.env`, chaves, `dist/`, `node_modules`. Nunca colocar `service_role` no frontend — só a chave ANON (pública por natureza).
- Mexer em CI/CD, Firebase ou deploy.
- Push direto na `main`.

## 3. Estrutura

- A **raiz deste repo é espelho 1:1 de `CorpoInteligente/frontend/`** (o AI Studio exige o app na raiz).
  Caminho relativo a `frontend/` = caminho na raiz daqui. Ao criar arquivo novo, informe em qual caminho
  ele viveria em `frontend/`.
- Não criar estrutura paralela (`apps/`, `packages/`, `server/`).
- Chamada autenticada **só** por `api.ts` → token provider (`supabase.auth.getSession()`); nunca ler token do `localStorage` na mão (token expirado devolvia 401).
- Datas calculadas a partir da data de hoje do cliente; nunca hardcodar.
- UI em **português do Brasil**.

## 4. Mapa do código

| Arquivo | Linhas | Papel |
|---|---|---|
| `src/App.tsx` | 2.480 | praticamente toda a UI e o fluxo (onboarding → cálculo → plano → histórico) |
| `src/api.ts` | 262 | cliente da Edge Function `calculations`; token provider + fallback localStorage |
| `src/supabase.ts` | 13 | `createClient` + registro do token provider (evita ciclo de import) |
| `src/calc.ts` | 136 | fórmulas locais (TMB, macros, IMC, progressão) |
| `src/trainingPlan.ts` / `dietaPlan.ts` / `strategyPlan.ts` | 101 / 92 / 104 | geradores de plano |
| `src/exerciseCatalog.ts` | 3.501 | catálogo estático de exercícios (304 KB) importado direto |
| `src/SetTimer.tsx` | 60 | cronômetro de série |
| `src/styles.css` | — | design tokens da paleta Grafite/Lime (dark-first) |
| `src/main.tsx` | 10 | bootstrap |

## 5. Melhorias APROVADAS — reimplementar aqui, uma por commit

Vieram do experimento no repo `shapinfoma_gemini` e devem ser refeitas sobre esta base,
respeitando as regras das seções 1–3:

1. **Quebra do god component**: extrair `App.tsx` em componentes de tela e hooks por domínio (onboarding, cálculo, plano, histórico, treino, performance), preservando nomes e comportamento.
2. **`calc.ts` estendido**: streak semanal, classificação de % de gordura, proteína por kg, formatação de telefone BR e de data BR. Funções puras e exportadas.
3. **Testes com Vitest** (`src/calc.test.ts`) cobrindo essas funções puras. Sem teste de DOM.
4. **ErrorBoundary** com fallback visível ("Algo saiu do esperado") e log no console.
5. **`src/utils/validation.ts`**: CPF válido/opcional, faixas numéricas (idade 10–110, peso 25–350 kg, altura 100–250 cm) com uma mensagem por formulário, validação de imagem (JPG/PNG/WebP ≤ 5 MB). CPF: só formato e faixa, sem mudar regra de negócio.
6. **`src/utils/pdfExport.ts`**: PDF **multipágina** com `jspdf` + `html2canvas` carregados por `import()` dinâmico (fora do bundle inicial).
7. **`src/utils/whatsappShare.ts`**: copiar resumo do plano para a área de transferência.
8. **Cronômetro de série** com alerta sonoro e botão de silenciar (Web Audio API; sem arquivo de áudio externo).
9. **Registro de treino do dia** pelas ações existentes `save_exercise_log` / `get_exercise_log`.
10. **Code splitting**: `manualChunks` separando `vendor-react`, `vendor-supabase`, `vendor-charts`, `vendor-pdf`, `exercise-catalog`, e limite de aviso do Vite em 600 kB.

**Não portar**: Tailwind, `motion`, `express`, `dotenv`, `@google/genai`, `server.js`, `bun.lock`,
`metadata.json` com capacidade server-side, README apagado e a copy de marketplace.

## 6. Fila de problemas medidos (backlog, não fazer junto)

1. **Bundle**: chunk principal **1.186 kB (288 kB gzip)**; `jspdf` (357 kB) e `html2canvas` (201 kB) no carregamento inicial → coberto pelo item 6/10 da seção 5.
2. **Catálogo**: `exerciseCatalog.ts` com 3.501 linhas importadas inteiras → JSON + import dinâmico ou split por grupo muscular.
3. **God component**: `App.tsx` com **61 `useState`** e **11 `useEffect`** → item 1 da seção 5.
4. **Zero testes** → item 3 da seção 5.
5. **Sem `ErrorBoundary`** → item 4 da seção 5.
6. `tsconfig` com `noUnusedLocals`/`noUnusedParameters` desligados → ligar e limpar.
7. **Acessibilidade**: revisar `label`/`aria` nos inputs e o foco/teclado do `SetTimer`.

## 7. Como entregar

1. Branch de trabalho: `ai-studio/<tema-curto>` (ex.: `ai-studio/pdf-multipagina`). **Nunca** `main`.
2. Commits pequenos, um assunto por commit, mensagem em português no padrão `tipo(escopo): descrição` (`feat`, `fix`, `refactor`, `test`, `chore`).
3. Antes de dizer que está pronto, rodar e colar a saída de:
   ```bash
   npm ci
   npx tsc --noEmit
   npm test
   npm run build
   ```
4. Se algum arquivo novo precisar existir fora do espelho de `frontend/`, avisar explicitamente.
5. Nada de "melhorias extras" no mesmo commit. Outro problema encontrado: listar no fim da resposta como sugestão.

## 8. Definição de pronto

- `npm ci` instala **sem** `--legacy-peer-deps` e sem `ERESOLVE`.
- `npx tsc --noEmit` sem erros; `npm test` verde; `npm run build` conclui.
- Nenhum item da seção 2 presente (conferir `package.json`, `src/` e a raiz).
- Paleta e tokens intactos; telas afetadas conferidas com contraste AA.
- Diff restrito ao tema pedido.

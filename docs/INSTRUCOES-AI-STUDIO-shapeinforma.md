# Instruções — colocar o ShapeInForma no padrão de arquitetura correto (mantendo as melhorias do Gemini)

**Versão:** 06/12/2026 · **Repositório de destino:** `pipeman8n/CorpoInteligente-lab`
**Contrato técnico oficial:** `GEMINI.md` na raiz do mesmo repo (commit `e2694c8`)
**Este documento** é o roteiro humano: o que fazer, em que ordem, e o que colar no AI Studio.

---

## 1. Por que este documento existe

O Google AI Studio (via Gemini) trabalhou sobre o app e entregou melhorias reais, mas **não** no
`CorpoInteligente-lab`: ele exportou um repositório novo, `pipeman8n/shapinfoma_gemini` (nome até com
typo), criado em **06/12/2026 01:15 UTC = 05/12/2026 22:15 no horário de Brasília**.

O conteúdo é bom; a arquitetura não. Medido por auditoria:

| Item | Situação encontrada | Veredito |
|---|---|---|
| Componentização do `App.tsx` | 2.480 → 2.240 linhas + 14 componentes + 4 utils | **Manter** |
| `calc.ts` | 136 → 219 linhas, 7 funções novas | **Manter** |
| Testes | `calc.test.ts` com 10 testes (verde) | **Manter** |
| ErrorBoundary | presente | **Manter** |
| Cronômetro com som, treino do dia, PDF multipágina, copiar p/ WhatsApp | presentes | **Manter** |
| Validação de faixas / CPF / imagem ≤ 5 MB | presentes | **Manter** |
| Code splitting (`manualChunks`) | presente | **Manter** |
| React 19 + Vite 8 + TypeScript 7.0.2 + jsPDF 4 | salto de stack inteiro | **Rejeitar** |
| `@google/genai`, `express`, `dotenv`, `server.js` | dependências mortas + runtime Node | **Rejeitar** |
| `metadata.json` com `MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API` | declara servidor que não existe no repo | **Rejeitar** |
| Tailwind 4 + preflight sobre 2.351 linhas de CSS escrito à mão | CSS reescrito (554 → 2.351 linhas) | **Rejeitar** |
| `motion` (animações) | dependência nova de UI | **Rejeitar** |
| `bun.lock` num projeto npm; README apagado; `.gitignore` trocado | higiene de repo | **Rejeitar** |
| Copy “Avaliação Corporal e Profissionais” / marketplace | mudança de posicionamento | **Decisão sua, não da IA** |

Resultado da auditoria que rodei: `tsc --noEmit` limpo, `vitest` 10/10, `vite build` em 7,42 s —
o código **funciona**; ele apenas não serve para produção no formato em que foi entregue.
Um detalhe importante: como o AI Studio injeta um `server.js` com chave Gemini no ambiente dele,
o app publicado lá **não é reproduzível** a partir do repositório exportado.

---

## 2. Os três repositórios e o papel de cada um

- **`pipeman8n/CorpoInteligente`** — produção. Frontend em `frontend/`, CI publica em Firebase Hosting
  (`https://shapeinforma.holofoti.com`) a cada push na `main` que toque `frontend/**`.
  **Nunca apontar o AI Studio para cá.**
- **`pipeman8n/CorpoInteligente-lab`** — sandbox. Espelho 1:1 de `frontend/` na raiz (o Build do AI Studio
  exige o app na raiz). Sem CI, sem deploy. **É aqui que o AI Studio deve trabalhar.**
- **`pipeman8n/shapinfoma_gemini`** — experimento do AI Studio. **Somente referência** de código e
  comportamento. Não apagar, não usar como base, não fazer merge.

---

## 3. Passo 1 — apontar o AI Studio para o repositório correto

1. Manter o `shapinfoma_gemini` como referência (não apagar).
2. AI Studio → **Build** → **+ (Add files)** → **Import from GitHub**.
3. Autorizar o GitHub App do AI Studio marcando **Only select repositories** e incluir
   `pipeman8n/CorpoInteligente-lab`. **Nunca** “All repositories”.
4. Selecionar o repo e a branch `main`.
5. Verificar que o agente lista o `GEMINI.md` na raiz — é o briefing que ele deve ler.

---

## 4. Passo 2 — mensagem inicial para colar no chat do AI Studio

```text
Antes de qualquer coisa: leia o arquivo GEMINI.md na raiz deste repositório e trate-o
como contrato não negociável. Ele define stack fixa, lista de proibições, estrutura
e o que pode ser alterado.

Contexto: as melhorias listadas na seção 5 do GEMINI.md vieram de um experimento
anterior no repositório pipeman8n/shapinfoma_gemini. Elas são boas e devem ser
mantidas — mas foram entregues junto com violações de arquitetura que eu não aceito
(runtime Node/Express injetado, @google/genai no cliente, Tailwind sobre o CSS
escrito à mão, React 19 + Vite 8 + TypeScript 7 sem aprovação, bun.lock, README
apagado, copy de marketplace não pedida).

Tarefa: numa branch chamada ai-studio/port-melhorias, reimplemente as 10 melhorias
da seção 5 sobre a base atual, uma por commit, cada commit no padrão tipo(escopo).
Use o repo shapinfoma_gemini apenas como REFERÊNCIA de comportamento e de código —
copie a lógica, não as dependências.

Restrições que valem para todos os commits:
- React 18.3, Vite 5.4, TypeScript 5.6, jspdf 2.5, npm com package-lock.json.
- Sem Tailwind, sem motion, sem express/dotenv/@google/genai/server.js.
- Toda IA continua passando pela Edge Function calculations. Nenhuma chave no cliente.
- Não reescreva src/styles.css; só acrescente o necessário. Paleta Grafite/Lima intacta.
- Não altere as ações da Edge Function nem os textos de posicionamento do produto.
- Não apague README.md, GEMINI.md ou .gitignore.

Entregue no fim: saída de npm ci, npx tsc --noEmit, npm test e npm run build, e a
lista de arquivos novos com o caminho que eles teriam em frontend/ do repositório
de produção. Se algo da seção 2 for inevitável, pare e me pergunte antes.
```

---

## 5. Passo 3 — modelo para cada pedido seguinte

```text
Tarefa: <o que você quer, em uma frase>.
Mantenha o GEMINI.md como contrato. Branch ai-studio/<tema>. Um assunto por commit.
Antes de responder, rode npm ci, npx tsc --noEmit, npm test e npm run build e cole
a saída. Diff restrito ao pedido.
```

Pedidos de exemplo, já no formato certo:

- `Tarefa: separar o catálogo de exercícios em import dinâmico por grupo muscular.`
- `Tarefa: adicionar aria-label e navegação por teclado no cronômetro de série.`
- `Tarefa: ligar noUnusedLocals e noUnusedParameters no tsconfig e limpar o que aparecer.`
- `Tarefa: revisar contraste AA das telas de Painel e Meus Cálculos.`

---

## 6. Passo 4 — o contrato (resumo fiel do `GEMINI.md`)

### 6.1 Stack fixa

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

Gerenciador: **npm** + `package-lock.json`. Permitido adicionar apenas `vitest` (dev) e `lucide-react`.

### 6.2 Proibido — bloqueia a entrega

- Runtime Node: `server.js`, `server.ts`, `express`, `dotenv`, `tsx`, `esbuild` explícito no `package.json`.
- Chamada direta a LLM no cliente: `@google/genai`, `GEMINI_API_KEY`, qualquer chave de modelo.
- `metadata.json` com capacidade server-side.
- Tailwind / autoprefixer / preflight; reescrever o CSS por estética.
- `motion` ou biblioteca de animação (usar CSS transitions).
- Trocar paleta ou tokens. Paleta **Grafite/Lima, dark-first**, contraste AA (4.5:1 texto, 3:1 UI).
  Tokens: `--bg`, `--surface`, `--border`, `--text`, `--muted`, `--accent`, `--accent-fg`, `--accent-ink`.
- Criar, renomear ou remover ações da Edge Function `calculations`.
- Mudar textos de posicionamento do produto sem pedido explícito.
- Apagar `README.md`, `GEMINI.md`, `.gitignore`; trocar o `.gitignore`.
- Commitar `.env`, chaves, `dist/`, `node_modules`. Nunca `service_role` no frontend (só a ANON).
- Mexer em CI/CD, Firebase ou deploy. Push direto na `main`.

### 6.3 Estrutura

- Raiz do repo = espelho 1:1 de `CorpoInteligente/frontend/`. Arquivo novo deve ser informado com o
  caminho equivalente em `frontend/`.
- Sem estrutura paralela (`apps/`, `packages/`, `server/`).
- Chamada autenticada só por `api.ts` → token provider (`supabase.auth.getSession()`); nunca ler token
  do `localStorage` na mão.
- Datas calculadas a partir da data de hoje do cliente; nunca hardcodar. UI em pt-BR.

### 6.4 Melhorias aprovadas (as 10 a portar)

1. Quebra do god component: `App.tsx` em componentes de tela + hooks por domínio (onboarding, cálculo,
   plano, histórico, treino, performance).
2. `calc.ts` estendido: streak semanal, classificação de % de gordura, proteína por kg, formatação de
   telefone BR e de data BR — funções puras exportadas.
3. Testes com Vitest em `src/calc.test.ts` (só funções puras, sem DOM).
4. ErrorBoundary com fallback visível e log no console.
5. `src/utils/validation.ts`: CPF válido/opcional, faixas (idade 10–110, peso 25–350 kg, altura
   100–250 cm), imagem JPG/PNG/WebP ≤ 5 MB.
6. `src/utils/pdfExport.ts`: PDF multipágina com `jspdf` + `html2canvas` por `import()` dinâmico.
7. `src/utils/whatsappShare.ts`: copiar resumo do plano.
8. Cronômetro de série com alerta sonoro e botão de silenciar (Web Audio API, sem arquivo externo).
9. Registro de treino do dia pelas ações `save_exercise_log` / `get_exercise_log`.
10. Code splitting: `manualChunks` com `vendor-react`, `vendor-supabase`, `vendor-charts`,
    `vendor-pdf`, `exercise-catalog`; aviso de chunk em 600 kB.

---

## 7. Passo 5 — definição de pronto (o que eu confiro na entrega)

- `npm ci` instala **sem** `--legacy-peer-deps` e sem `ERESOLVE`.
- `npx tsc --noEmit` sem erros · `npm test` verde · `npm run build` conclui.
- `package.json` sem `express`, `dotenv`, `@google/genai`, `tailwindcss`, `motion`; sem `bun.lock` na raiz.
- `metadata.json` sem capacidade server-side; nenhum `server.js`/`server.ts`.
- `styles.css` com os mesmos tokens e a mesma paleta; sem preflight de Tailwind.
- Nenhuma ação nova de Edge Function; nenhum hero/CTA alterado.
- Diff restrito ao tema pedido (commits `chore:` misturados com `feat:` indicam pacote).

---

## 8. Passo 6 — como isso chega em produção

1. Aprovar a melhoria no `-lab` (revisão minha + build verde).
2. Portar para `frontend/` no repo de produção **por PR revisado**, um tema por PR.
3. O merge na `main` tocando `frontend/**` dispara o CI e publica em `https://shapeinforma.holofoti.com`.
4. Nunca publicar direto pelo AI Studio como se fosse produção: o snapshot do AI Studio é laboratório.

---

## 9. Erros conhecidos (para não repetir)

- **`npm install` falhando com `ERESOLVE`** no `shapinfoma_gemini`: `vite@8.4.1` exige peer
  `esbuild ^0.27 || ^0.28`, mas o projeto fixa `^0.25.0`. Com `--legacy-peer-deps` instala (273 pacotes,
  22 s). No padrão correto (Vite 5.4) o problema não existe; se voltar, é sinal de que mexeram na stack.
- **App “publicado” no AI Studio não é o repo**: a plataforma injeta `server.js` + chave Gemini. O artefato
  publicado não é reproduzível fora dela. Vale como demonstração, não como build.
- **Tailwind 4 com preflight** sobre CSS legado altera `button`/`input`/espaçamentos em telas que não
  foram testadas (Painel, Meus Cálculos, área do profissional — todas atrás de login).
- **Repo exportado com nome errado** (`shapinfoma`) e README apagado: sintoma de agente que não recebeu
  contrato. É exatamente o que o `GEMINI.md` previne.
- Se o agente insistir duas vezes na mesma violação, portar as melhorias manualmente custa menos do que
  negociar — nesse caso, avisar e seguir pelo caminho manual.

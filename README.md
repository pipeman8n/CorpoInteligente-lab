# CorpoInteligente-lab — sandbox para o Google AI Studio

Espelho **achatado** do frontend do ShapeInForma (repo de produção: `pipeman8n/CorpoInteligente`).
Existe por dois motivos:

1. O Build do Google AI Studio espera o app na **raiz** do repositório (React + runtime Node).
   No repo de produção o frontend vive em `frontend/`.
2. **Isolamento**: o repo de produção tem GitHub Actions que publica em Firebase Hosting
   (`https://shapeinforma.holofoti.com`) a cada push na `main` que toque `frontend/**`.
   O AI Studio dá push direto no branch conectado, sem PR. Apontar ele para a `main` de produção
   significaria deploy automático de qualquer alteração da IA. Aqui não existe CI nenhum.

## Como usar no AI Studio
1. `https://aistudio.google.com/apps` → **Build**
2. No campo de prompt: **+ (Add files)** → **Import from GitHub**
3. Autorizar o GitHub App do AI Studio com acesso **apenas** a este repositório
4. Selecionar `pipeman8n/CorpoInteligente-lab` e a branch `main`
5. O agente lê `GEMINI.md` (briefing, regras e fila de melhorias) e `src/`

Sync depois em **Settings (⚙️) → GitHub**: Push / Pull, com diálogo de conflitos.

## Rodar local
```bash
npm ci
npm run dev
npm run build
```

## Regra de ouro
Nada deste repo vai para produção sozinho. Melhoria aprovada aqui é portada para
`frontend/` no repo de produção, por PR revisado.

## Atualizar o lab a partir da produção
Quando o frontend de produção evoluir, reespelhe (sem `node_modules`, `dist` nem config do Firebase):
```bash
rsync -a --delete \
  --exclude node_modules --exclude dist --exclude .firebase \
  --exclude firebase.json --exclude .firebaserc --exclude tsconfig.tsbuildinfo \
  /root/repos/CorpoInteligente/frontend/ /root/repos/CorpoInteligente-lab/
cd /root/repos/CorpoInteligente-lab && npm ci && git add -A && git commit -m "sync: espelha frontend de producao" && git push
```

## Publicar a partir do AI Studio (opcional)

O AI Studio publica em **Cloud Run gerenciado**, com URL própria — não mexe em
`shapeinforma.holofoti.com` nem no Firebase. Dois caminhos:

- **Google Cloud Starter Tier** — até **2 apps publicados**, sem projeto GCP e sem cartão.
  URL `https://<nome-que-voce-escolher>.ai.studio` (primeiro a pedir, leva).
  Não é elegível se a conta já teve conta de billing do Cloud ativa/antiga, se entra
  por Google Workspace, ou se o Google ainda não tem evidência de atividade suficiente.
- **Projeto Google Cloud pago** — libera domínio próprio, quotas e recursos maiores.

Passos: **Publish** (canto superior direito) → confirmar projeto → escolher o subdomínio
`.ai.studio` → **Publish your app**.

Duas coisas para não esquecer:
1. A versão publicada é uma **cópia congelada**: mudou o código, precisa **republish**.
2. Se o app usa login Supabase, a nova URL precisa entrar em **Site URL / Redirect URLs**
   no painel do Supabase Auth, senão o login quebra na URL publicada.

Produção continua sendo Firebase Hosting via GitHub Actions neste repo de trabalho:
o AI Studio é para revisar, testar e experimentar.

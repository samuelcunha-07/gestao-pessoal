# Gestão Pessoal — Pacote PWA Pronto

Conteúdo da pasta:
- `index.html` — Aplicativo completo (100% offline, sem dependências externas)
- `manifest.json` — Configuração do app para iPhone e Android
- `service-worker.js` — Cache para abrir sem internet
- `apple-touch-icon.png` (180x180) — Ícone do iPhone
- `icon-192.png` (192x192) e `icon-512.png` (512x512) — Ícones PWA/Android
- `favicon-32.png` (32x32) — Ícone da aba do navegador
- `.nojekyll` — Evita bloqueios no GitHub Pages

## Como publicar no GitHub Pages
1. Crie um repositório público no GitHub (ex.: `gestao-pessoal`).
2. Clique em **Add file > Upload files** e arraste TODOS os arquivos desta pasta (não a pasta em si — os arquivos soltos na raiz).
3. Clique em **Commit changes**.
4. Vá em **Settings > Pages > Build and deployment**.
5. Em **Source**, selecione `Deploy from a branch`. Em **Branch**, escolha `main` e pasta `/ (root)`. Clique em **Save**.
6. Aguarde cerca de 1 a 2 minutos e acesse o link gerado (`https://seuusuario.github.io/gestao-pessoal/`).

## Como instalar no iPhone
1. Abra o link `https://...` no **Safari** (não no Chrome nem dentro do WhatsApp).
2. Toque em **Compartilhar** > **Adicionar à Tela de Início** > **Adicionar**.

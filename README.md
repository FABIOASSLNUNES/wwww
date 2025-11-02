# GeminiBotRender (DIAG)

Bot de WhatsApp (Baileys) para Render, com rotas de diagnóstico:
- `/setup` — define a GEMINI_API_KEY (em memória)
- `/qr` — exibe QR para conectar o WhatsApp
- `/status` — mostra se há key e se o QR está pronto
- `/gemini?text=...` — testa a IA direto no navegador

## Deploy no Render
- Build: `npm install`
- Start: `node src/index.js`

Depois do deploy:
1) Abra `/setup` e cole sua chave (AIza…).
2) Abra `/qr` e escaneie com o WhatsApp.
3) Teste a IA em `/gemini?text=olá`.

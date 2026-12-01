# PapacoAWM0 — Oceanic Community

Site estático (HTML + CSS + JS + GSAP via cdnjs). Não precisa de build nem de `npm install`.

## Como publicar (Git → Vercel)
1. Crie um repositório no GitHub e suba estes arquivos na raiz.
2. Na Vercel: **Add New → Project**, escolha o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory vazios. Clique em **Deploy**.

## Arquivos
- `index.html` — o site inteiro (imagens embutidas)
- `vercel.json` — headers de segurança (CSP, HSTS, X-Frame-Options etc.)
- `robots.txt`, `.gitignore`

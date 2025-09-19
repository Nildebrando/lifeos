
# LifeOS Starter Kit

Estrutura:
- `web/` Next.js (PWA) com manifest e service worker simples
- `api/` Node/Express com rota `/health` e `/api/v1/cashflow`
- `mobile/` Expo React Native (opcional)
- `docker-compose.yml` Postgres + API para rodar local

## Rodando local
1) `cd api && cp .env.example .env`
2) Na raiz: `docker compose up -d` (sobe Postgres e API em :10000)
3) Em `web/`: `npm install && npm run dev` (http://localhost:3000)
   - Crie `web/.env.local` com `NEXT_PUBLIC_API_URL=http://localhost:10000`
4) Teste a API: `http://localhost:10000/health`

## Deploy (resumo)
- **Vercel** para `web/` (Next.js). Conecte o repo e a pasta root.
- **Render** para `api/` (Node). Crie Postgres e Web Service.
- DNS: `lifeosapp.com` → Vercel (A 76.76.21.21) e `api.lifeosapp.com` → CNAME do Render.

Ajuste CORS no backend e `NEXT_PUBLIC_API_URL` no web para o domínio da API.

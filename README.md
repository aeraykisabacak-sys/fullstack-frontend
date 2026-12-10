# fullstack-frontend

Node 26 + pnpm.

```bash
pnpm install
pnpm dev
```

## Backend URL

The backend URL is read from `VITE_API_URL` at **build time**.

- Dev: leave it empty, `/api` requests are proxied to `http://localhost:3000`.
- Production: create `.env.production` (see `.env.example`) or pass it inline:

```bash
VITE_API_URL=https://api.example.com pnpm build
```

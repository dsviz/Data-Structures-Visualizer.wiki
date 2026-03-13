This page covers how DSViz is deployed to production at [dsviz.app](https://dsviz.app) and how to deploy your own instance.

---

## Production Stack

| Layer | Technology |
|---|---|
| Frontend hosting | Static file host (Vite build output) |
| Backend hosting | Node.js server |
| Database | Supabase (hosted PostgreSQL) |
| CI/CD | GitHub Actions |

---

## Environment Variables

### Frontend (`src/.env`)

| Variable | Description | Example |
|---|---|---|
| `VITE_API_URL` | Base URL of the backend API | `https://api.dsviz.app` |

### Backend (`server/.env`)

| Variable | Description | Example |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@host:5432/db` |
| `JWT_SECRET` | Secret for signing auth tokens | A long random string |
| `PORT` | Port the Express server listens on | `4000` |

---

## Building for Production

**Frontend**
```bash
npm run build
```

Output is placed in `/dist`. Serve this directory from any static host (Vercel, Netlify, Cloudflare Pages, Nginx, etc.).

**Backend**
```bash
cd server
npm run build
npm start
```

The compiled output is in `server/dist/`. Run it with Node.js on any server or platform that supports Node 18+.

---

## Database Setup (Production)

**1. Create a Supabase project** at [supabase.com](https://supabase.com) and copy the connection string from the project settings.

**2. Set `DATABASE_URL`** in the backend environment to the Supabase connection string.

**3. Run migrations**
```bash
cd server
npx prisma migrate deploy
```

Use `migrate deploy` (not `migrate dev`) in production — it applies existing migrations without generating new ones.

**4. Seed the catalog**
```bash
npm run prisma:seed
```

---

## CI/CD with GitHub Actions

The `.github/workflows/` directory contains pipeline definitions that run on push to `main`:

- Install dependencies
- Run the backend test suite
- Build the frontend
- Deploy (configure to your hosting provider)

Set the following secrets in your GitHub repository settings:

| Secret | Description |
|---|---|
| `DATABASE_URL` | Production PostgreSQL connection string |
| `JWT_SECRET` | Production JWT secret |

---

## Deploying Your Own Instance

1. Fork the repository
2. Set up a Supabase project (or any PostgreSQL host)
3. Deploy the frontend `/dist` to Vercel, Netlify, or any static host
4. Deploy the backend to Railway, Render, Fly.io, or any Node.js host
5. Set environment variables on both
6. Run `prisma migrate deploy` and `prisma:seed` on the backend
7. Point `VITE_API_URL` at your backend URL and rebuild the frontend
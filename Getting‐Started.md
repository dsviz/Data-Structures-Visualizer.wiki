# Getting Started

This page walks you through installing, configuring, and running DSViz locally — both the frontend and the optional backend.

---

## Prerequisites

| Requirement | Version |
|---|---|
| Node.js | v18 or higher |
| npm or yarn | latest |
| PostgreSQL | 14+ (only needed for backend) |

PostgreSQL can be run locally or via Docker:
```bash
docker run --name dsviz-db -e POSTGRES_PASSWORD=yourpassword -p 5432:5432 -d postgres:14
```

---

## Frontend Setup

**1. Fork and clone**
```bash
git clone https://github.com/<your-username>/Data-Structures-Visualizer.git
cd Data-Structures-Visualizer
```

**2. Install dependencies**
```bash
npm install
```

**3. Configure environment**
```bash
cp .env.example .env
```

The default `VITE_API_URL` points to `http://localhost:4000` (the local backend). No changes needed if running both locally.

**4. Start the dev server**
```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## Backend Setup

The backend is optional for core visualizations. It is required for user accounts, saved sessions, and the algorithm catalog API.

**1. Install backend dependencies**
```bash
cd server
npm install
```

**2. Configure environment**
```bash
cp .env.example .env
```

Update the following in `server/.env`:

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Strong secret for signing auth tokens |

Example `DATABASE_URL`:
```
postgresql://postgres:yourpassword@localhost:5432/dsviz
```

**3. Run database migrations**
```bash
npx prisma migrate dev
```

**4. Seed algorithm metadata**
```bash
npm run prisma:seed
```

**5. Start the backend server**
```bash
npm run dev
```

The API will be available at `http://localhost:4000`.

---

## Running Both Together

Open two terminals:
```bash
# Terminal 1 — backend
cd server && npm run dev

# Terminal 2 — frontend
npm run dev
```

---

## Production Build
```bash
npm run build
```

Output is placed in the `/dist` directory and can be served by any static host.

---

## Running Tests
```bash
cd server
npm run test
```

The Jest suite covers health checks, catalog queries, and authentication flows using mocked Prisma interactions. No live database connection is required.

---

## Common Issues

| Problem | Fix |
|---|---|
| Port 3000 already in use | Change `VITE_PORT` in `.env` |
| Prisma migration fails | Check `DATABASE_URL` is correct and PostgreSQL is running |
| Frontend can't reach backend | Confirm `VITE_API_URL` matches the backend port |
| `npm install` fails | Ensure Node.js v18+ is installed (`node -v`) |

---

For architecture details see [[Architecture]]. For contributing see [[Contributing]].
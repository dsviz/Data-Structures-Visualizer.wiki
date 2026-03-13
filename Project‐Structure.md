A breakdown of every directory and file in the repository and what it is responsible for.

---

## Top-Level
```
Data-Structures-Visualizer/
├── .github/
├── docs/
├── public/
├── src/
├── server/
├── supabase/
├── supabase-proxy/
├── index.html
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
├── postcss.config.js
├── package.json
└── package-lock.json
```

| Path | Description |
|---|---|
| `.github/workflows/` | GitHub Actions CI/CD pipeline definitions |
| `docs/` | Technical documentation, architecture diagrams, screenshots |
| `public/` | Static assets served as-is (favicon, fonts, images) |
| `src/` | Frontend React application |
| `server/` | Backend Express API |
| `supabase/` | Supabase project configuration |
| `supabase-proxy/` | Reverse proxy config for Supabase |
| `index.html` | HTML entry point for Vite |
| `vite.config.ts` | Vite dev server and build configuration |
| `tailwind.config.js` | Tailwind CSS theme and plugin configuration |
| `tsconfig.json` | TypeScript configuration for the frontend |

---

## `src/` — Frontend Application
```
src/
├── components/
├── context/
├── data/
├── hooks/
├── pages/
└── utils/
```

### `components/`
Reusable UI components shared across multiple pages — control panels, speed sliders, step description boxes, navigation bars, buttons. Components here are purely presentational and receive props; they do not own state.

### `context/`
React context providers that wrap parts of the component tree. Used for concerns that need to be accessible deep in the tree without prop drilling — theme, auth state, or visualizer-wide settings.

### `data/`
Static constants and metadata about algorithms — names, categories, time/space complexity values, descriptions. This data is also seeded into the database via the backend seed script, so the two should stay in sync.

### `hooks/`
Custom React hooks. The most important are:
- Animation playback hook — manages the step index, timer, and playback controls
- Visualizer hook — ties algorithm selection, input, and step generation together

### `pages/`
One file (or folder) per major screen. Each data structure has its own page that composes the relevant visualizer component, control panel, and step description panel. Pages own the top-level state for their visualizer.

### `utils/`
Pure TypeScript utility functions with no React dependencies:
- Algorithm implementations (sorting, graph traversal, tree operations, etc.)
- Step generators for each algorithm
- General helpers (array cloning, graph building, etc.)

---

## `server/` — Backend API
```
server/
├── src/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── index.ts
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
└── .env.example
```

| Path | Description |
|---|---|
| `src/routes/` | Express route definitions |
| `src/controllers/` | Request handlers — business logic per route |
| `src/middleware/` | Auth middleware (JWT verification), error handling |
| `src/index.ts` | Server entry point, app bootstrap |
| `prisma/schema.prisma` | Database schema — tables, relations, types |
| `prisma/migrations/` | Auto-generated SQL migration history |
| `prisma/seed.ts` | Seeds algorithm catalog metadata into the database |
| `.env.example` | Template for required environment variables |

---

## `docs/`
Contains supplementary technical documentation not suited for the wiki — architecture diagrams as image files, component interaction diagrams, sequence diagrams, UML class and state diagrams, and screenshots used in documentation.

---

For how these pieces connect at runtime see [[Architecture]].
DSViz uses **Jest** for backend testing. Tests are located in `server/` and cover the API layer using mocked Prisma interactions — no live database connection is needed.

---

## Running the Tests
```bash
cd server
npm run test
```

To run in watch mode during development:
```bash
npm run test -- --watch
```

To see coverage:
```bash
npm run test -- --coverage
```

---

## What Is Tested

| Area | What's Covered |
|---|---|
| Health check | `GET /health` returns 200 and `{ status: "ok" }` |
| Algorithm catalog | `GET /api/algorithms` returns the seeded list |
| Single algorithm | `GET /api/algorithms/:id` returns correct data, 404 for unknown ID |
| Auth — register | Creates a user, returns JWT; rejects duplicate email |
| Auth — login | Returns JWT on valid credentials; rejects invalid credentials |

---

## Test Structure

Tests live alongside the source they cover or in a `__tests__/` directory:
```
server/
└── src/
    └── __tests__/
        ├── health.test.ts
        ├── algorithms.test.ts
        └── auth.test.ts
```

Each test file imports the Express app and uses `supertest` to make HTTP requests without starting a real server.

---

## Writing a New Test
```typescript
import request from 'supertest';
import app from '../index';

describe('GET /api/algorithms', () => {
  it('returns 200 and an array', async () => {
    const res = await request(app).get('/api/algorithms');
    expect(res.status).toBe(200);
    expect(Array.isArray(res.body)).toBe(true);
  });
});
```

### Mocking Prisma

All database calls are mocked so tests run without PostgreSQL:
```typescript
jest.mock('@prisma/client', () => ({
  PrismaClient: jest.fn().mockImplementation(() => ({
    algorithm: {
      findMany: jest.fn().mockResolvedValue([/* mock data */]),
      findUnique: jest.fn().mockResolvedValue(/* mock data */),
    }
  }))
}));
```

---

## Frontend Testing

Frontend unit tests are not yet part of the test suite. Contributions adding Vitest-based component tests are welcome — see [[Contributing]].

---

## CI

Tests run automatically on every push and pull request via GitHub Actions. See `.github/workflows/` for the pipeline definition. PRs will not be merged if tests are failing.
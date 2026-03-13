Contributions of all kinds are welcome — new algorithms, bug fixes, documentation improvements, UI polish, or tests.

---

## Before You Start

- Read the [[Code of Conduct]] — all contributors are expected to follow it
- Check open issues to see if someone is already working on the same thing
- For significant new features, open an issue to discuss the approach before writing code

---

## Workflow

**1. Fork the repository**

Click **Fork** on the GitHub repository page to create a copy under your account.

**2. Clone your fork**
```bash
git clone https://github.com/<your-username>/Data-Structures-Visualizer.git
cd Data-Structures-Visualizer
```

**3. Create a feature branch**
```bash
git checkout -b feature/your-feature-name
```

Use a descriptive branch name:
- `feature/heap-sort-visualizer`
- `fix/bfs-step-description`
- `docs/update-contributing-guide`

**4. Make your changes**

Follow the code style and patterns already in the codebase. Run the linter before committing:
```bash
npm run lint
```

**5. Commit your changes**

Write clear, concise commit messages in the imperative mood:
```
Add heap sort step generator
Fix off-by-one error in binary search steps
Update architecture diagram in docs
```

**6. Push and open a Pull Request**
```bash
git push origin feature/your-feature-name
```

Then open a Pull Request against the `main` branch of the original repository. Fill in the PR description — what it does, why, and any notes for the reviewer.

---

## Code Standards

- **TypeScript** — all new code must be typed; avoid `any`
- **Pure functions** — algorithm step generators must have no side effects
- **Component props** — all component props must have explicit types
- **No inline styles** — use Tailwind utility classes
- **Linting** — code must pass ESLint (`npm run lint`) before merging

---

## Adding a New Algorithm

See the dedicated [[Adding a New Algorithm]] guide for the full step-by-step walkthrough.

---

## PR Checklist

- [ ] Branch is up to date with `main`
- [ ] Linter passes (`npm run lint`)
- [ ] Tests pass (`cd server && npm run test`)
- [ ] New algorithm (if any) follows the step generator pattern
- [ ] Metadata added to `src/data/algorithms.ts`
- [ ] PR description explains what changed and why

---

## Getting Help

If you are stuck, open an issue with your question or tag it `help wanted`. The maintainers are happy to help you get unstuck.
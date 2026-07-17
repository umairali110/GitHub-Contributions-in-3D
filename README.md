# contrib3d — GitHub Contributions in 3D

Turn any GitHub user's contribution graph into an animated 3D isometric visualization — embeddable in a README, or viewable instantly from the terminal.

---

##  What It Does

GitHub's default contribution graph is a flat grid of green squares. **contrib3d** takes that same data and renders it as a 3D isometric skyline — the more you code on a given day, the taller the bar.

Two ways to use it:

**1. Embed it in a GitHub README**
```markdown
![3D Contributions](https://github3d-production.up.railway.app/contributions/YOUR_USERNAME/image.svg)
```

**2. Run it from any terminal**
```bash
npx contrib3d your-username
```
No installation, no signup — it opens directly in your browser.

---

## Features

- **Live GitHub data** — pulled directly from GitHub's GraphQL API
- **Multiple color themes** — classic, dark, neon, fire, ocean, purple, sakura
- **Custom colors** — pass any hex color, or a two-color gradient
- **Custom size** — control width/height for different layouts
- **Animation styles** — rise, wave, fade, bounce, or none
- **Transparent background** option for custom embedding
- **Year selector** — view any past year, not just the current one
- **Fast repeat loads** — contribution data is cached, so it doesn't hit GitHub on every request

---

## 🏗️ Architecture

```
User (README embed or CLI)
        │
        ▼
  NestJS API  ──────────────►  PostgreSQL (Prisma)
        │                        cache check
        │  (if stale/missing)
        ▼
  GitHub GraphQL API
        │
        ▼
  Isometric SVG generated
  (animated, themeable)
        │
        ▼
  Image returned to the browser
```

**Backend:** NestJS (TypeScript)
**Database:** PostgreSQL + Prisma ORM
**Data source:** GitHub GraphQL API
**Rendering:** Custom-built isometric SVG generator (no Three.js, no headless browser — pure projection math)
**Deployment:** Railway
**CLI:** Published on npm as `contrib3d`

---
## 💻 Using the CLI

Install globally for the fastest experience:
```bash
npm install -g contrib3d
contrib3d your-username
```

Or run it without installing:
```bash
npx contrib3d your-username
```

### CLI Options
```bash
contrib3d torvalds --year 2024
contrib3d torvalds --theme neon
contrib3d torvalds --color ff0000
contrib3d torvalds --primary ff6b00 --secondary 1a1a2e
contrib3d torvalds --width 1200 --height 400
contrib3d torvalds --animation wave
contrib3d torvalds --transparent
```

---

## 🧠 What I Learned Building This

This project touched almost every layer of a real-world full-stack application — and came with real, unglamorous debugging along the way:

- A Prisma major-version upgrade that broke schema config overnight
- A database authentication error from a leftover placeholder in `.env`
- An npm package (`open`) that silently failed because it's ESM-only — replaced with a direct `child_process.spawn` call
- npm's package-naming rules rejecting three different package names before one was finally accepted
- Understanding the real difference between "my code is slow" and "`npx` itself has overhead" — confirmed with actual timing benchmarks

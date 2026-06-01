# Setup

Requirements: **Node ≥ 22.16** and **pnpm ≥ 10.22**.

```bash
node --version    # must be >= 22.16
pnpm --version    # must be >= 10.22
```

If pnpm is missing: `npm install -g pnpm` or `corepack enable && corepack prepare pnpm@latest --activate`.

## First-time install

Run these four commands from the repo root:

```bash
# 1. Install all workspace dependencies (~3-5 min)
pnpm install

# 2. Build all packages (~3 min)
pnpm build

# 3. Create your local env file (gitignored — put real secrets here)
cp .env.local.example .env.local
#    then edit .env.local and fill in N8N_AI_ANTHROPIC_KEY=sk-ant-...

# 4. Start n8n
pnpm exec dotenvx run -f .env.local -- pnpm --filter=n8n start
```

Open **http://localhost:5678**. First boot runs DB migrations (~30s) — wait for `Editor is now accessible via:` in the terminal.

## Daily dev (hot reload backend + frontend)

```bash
pnpm exec dotenvx run -f .env.local -- pnpm dev
```

## Troubleshooting

**Port 5678 already in use** — a previous n8n is still running:
```bash
lsof -nP -iTCP:5678 -sTCP:LISTEN -t | xargs kill
```

**`pnpm dev` stuck / not all packages running** — kill any stale turbo / tsc-watch / nodemon and retry:
```bash
pkill -f "turbo run dev"
pkill -f "tsc.*--watch"
pkill -f nodemon
```

**Data location** — workflows, credentials, the SQLite DB all live in `~/.n8n/`. Delete that folder to fully reset.

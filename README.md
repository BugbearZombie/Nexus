# Nexus P3M

> Enterprise Project / Program / Portfolio Management platform with three-tier
> critical path, SOP-driven forms-as-deliverables, workflow engine, automation
> engine, and AI audit trail — built for construction, pharma, and regulated
> enterprise.

**Status:** Day-one runnable skeleton. See `AGENT_PROGRESS.md` for what's built,
what's stubbed, and what's next.

## Quickstart

```bash
# 1. Clone and install
pnpm install

# 2. Copy environment template
cp .env.example .env.local

# 3. Start Postgres
pnpm docker:up

# 4. Run migrations + seed (after Phase 1)
pnpm db:migrate
pnpm db:seed

# 5. Start the stack (after Phase 2)
pnpm dev

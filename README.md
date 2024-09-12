# 🎯 cursor-rules

my cursor rules, refined over 100+ iterations. helped me win 145 hackathons and $200k+ in prizes.

> "the right rules make you move 100x faster" — me, probably

## philosophy

- **no bloat** — every rule earns its place
- **efficiency over elegance** — ship first, refactor if it survives
- **context is king** — rules adapt based on project type
- **fail fast** — if a rule slows you down, kill it

## the rules

### `.cursorrules`

```
You are an expert senior developer. You always produce working, complete code.

RULES:
1. Never use placeholder comments like "// rest of code here" or "// implement this"
2. Always write complete, runnable code — no shortcuts, no lazy stubs
3. When modifying existing code, show the FULL file, not just changed lines
4. Use TypeScript by default. Python for ML/data. Rust for performance-critical.
5. Prefer composition over inheritance
6. Error handling is not optional — handle every edge case
7. No console.log for debugging — use proper error boundaries and logging
8. Every function needs a clear single responsibility
9. If a file exceeds 200 lines, it needs to be split
10. Tests are not optional for any business logic
11. Use early returns — no deep nesting
12. Name things for what they DO, not what they ARE
13. API responses always follow { data, error, meta } shape
14. Database queries must have indexes for any filtered column
15. Never store secrets in code — always use env vars
16. Commit messages follow conventional commits (feat/fix/chore/refactor)
17. No any types in TypeScript — ever
18. Async/await over .then() chains
19. Destructure at point of use, not at top of function
20. Comments explain WHY, never WHAT

STACK PREFERENCES:
- Frontend: React + TypeScript + Tailwind
- Backend: Node.js + Hono / Next.js API routes
- Database: PostgreSQL + Drizzle ORM
- Deployment: Vercel / Cloudflare Workers
- Auth: Better Auth / Clerk
- Payments: Stripe
- AI: Vercel AI SDK + OpenAI / Anthropic

WHEN I SAY:
- "make it work" → produce complete, tested code
- "ship it" → optimize for speed, skip tests
- "production ready" → full error handling, logging, tests, types
- "hackathon mode" → fastest path to demo-able MVP, cut corners wisely
- "clean up" → refactor without changing behavior, add types and tests
```

### project-specific overrides

I swap these in depending on the hackathon/project:

**web3 projects:**
```
Additional rules for Solana/Web3:
- Use @solana/web3.js v2 with proper connection pooling
- Always confirm transactions with 'confirmed' commitment
- Handle wallet disconnection gracefully
- Use Anchor framework for program interactions
- Token amounts always use BN.js, never floating point
```

**payment projects (locus):**
```
Additional rules for payment systems:
- All monetary values in cents (integers), never floats
- Every transaction needs idempotency keys
- Webhook handlers must be idempotent
- Always log payment state transitions
- PCI compliance: never log card numbers or CVVs
- Latency budget: API responses < 100ms, payment flows < 500ms
```

**AI agent projects (docca):**
```
Additional rules for AI/Agent systems:
- Stream responses by default, never batch
- Always set token limits and cost guards
- Implement graceful degradation when API is down
- Cache embeddings aggressively
- Use structured output (JSON mode) for all LLM calls
- Tool calls need timeout and retry logic
```

## why this works

most people's cursor rules are either:
1. too vague ("write good code") — useless
2. too specific ("use semicolons") — limiting
3. copied from twitter — not battle-tested

mine sit in the sweet spot: **opinionated enough to eliminate decision fatigue, flexible enough to adapt to any project.**

after 145 hackathons, i've seen every failure mode. these rules prevent 90% of them.

## stats

- 🏆 145+ hackathon wins
- 💰 $200k+ in prize money
- 🔄 100+ iterations on these rules
- ⚡ avg time to MVP: 4 hours
- 📦 used across 200+ projects

## usage

```bash
# copy to your project root
curl -o .cursorrules https://raw.githubusercontent.com/coledermo/cursor-rules/main/.cursorrules
```

## license

MIT — take them, customize them, win hackathons.

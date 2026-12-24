# Workflow, Prompt Refiner & Reference Map

## 1. Step 0: Prompt Refiner & Focus Lock

When a prompt is brief, messy, or vague (e.g., *"build me an invoice app"* or *"bikin web toko aman rapih"*):
1. **Refine the request automatically:** Extract explicit goals plus implied security, UI state, and validation needs.
2. **Classify scope (`Quick` / `Bounded` / `Architectural`):**
   - **Quick:** Tiny fix or question -> apply Golden Rules directly, short reply.
   - **Bounded:** Scoped edit inside an existing readable flow -> share a 2-5 line plan, confirm, then build.
   - **Architectural:** New app, major feature, or unclear requirements -> compare 2-3 approaches, write a **PRD Blueprint** (`references/prd-blueprint.md`), self-review for placeholders, and wait for user approval before coding.
3. **Engage Focus Lock:** Pin the approved goal and slice list so the assistant never drifts into unrequested refactors or side quests.

---

## 2. On-Demand Reference Map (v0.4.0)

Core `SKILL.md` stays lean (~1,490 words) and routes the AI directly to the right reference only when needed:

| Situation | Reference Loaded |
|---|---|
| Vague prompts, slice execution, session handoff | `references/workflow.md` |
| New app, major feature, architectural trade-offs | `references/prd-blueprint.md` |
| UI/UX craft, WCAG contrast, responsive layout, system flow | `references/design-and-architecture.md` |
| Clean code, 4 UI states, DB migrations/transactions, refactoring | `references/quality-and-data-safety.md` |
| Auth, APIs, uploads, OWASP guards, security audit | `references/security-checklist.md` |
| Local codebase tools, prompt-injection guard, Secret Shield | `references/tool-orchestration.md` |
| Stack/version traps (Next.js, Tailwind, React, Laravel, Python, Flutter, Go, Rust, Docker, Prisma/Drizzle, Supabase/Firebase) | `references/stack-pitfalls.md` |
| Errors, crashes, failing tests, repeated bugs | `references/debugging-protocol.md` |
| Full verification checklist & Change/Audit Report | `references/verification-checklist.md` |
| Clear communication in English or natural Indonesian | `references/beginner-communication.md` |

---

## 3. Local-First Checks & Anti-Half-Baked Execution

- **Local-First Inspection (`Rule #14`):** Check `package.json`, lockfiles, `node_modules/`, `.d.ts`, `site-packages/`, `vendor/`, and `--help` first. External lookups happen only when explicitly requested by the user.
- **Complete Slices (`Rule #16`):** Zero `// TODO`, `// implement later`, `... existing code ...`, or empty `onClick={() => {}}` stubs.
- **Clean Code & UI Completeness:** Guard clauses, DRY helpers, safe migrations, atomic transactions, all 7 interactive states, and all **4 UI States** (Loading, Empty, Error, Success).

---

## 4. Confidence Labels

| English | Indonesian | Meaning |
|---|---|---|
| `[Certain]` | `[Pasti]` | Verified by running a command or reading project files |
| `[Likely]` | `[Kemungkinan]` | Strong inference from code/errors, not yet run |
| `[Unsure]` | `[Belum yakin]` | Unverified across versions/environments; check before relying on it |

---

## 5. Evidence-Based Debugging & Change Audits

- **Debugging Protocol:** Read full error -> Reproduce -> Form **one** hypothesis -> Make **one** change -> Verify -> If failed, **undo** before trying next hypothesis -> Stop after 3 failures and step back.
- **Change & Audit Reports (`references/verification-checklist.md`):** Non-trivial tasks end with a structured file-by-file changelog, Quality/Design/Security audit table, verified command output, and a **Session Handoff** block for multi-session continuity.
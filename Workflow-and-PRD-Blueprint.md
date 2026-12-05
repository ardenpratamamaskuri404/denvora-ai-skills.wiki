# Workflow, Prompt Refiner & Design Craft

## 1. Step 0: Prompt Refiner & Focus Lock

When a prompt is brief, messy, or vague (e.g., *"build me an invoice app"* or *"bikin web toko aman rapih"*):
1. **Refine the request automatically:** Extract explicit goals plus implied security, UI state, and validation needs.
2. **Classify scope (`Quick` / `Bounded` / `Architectural`):**
   - **Quick:** Tiny fix or question → apply Golden Rules directly, short reply.
   - **Bounded:** Scoped edit inside an existing readable flow → share a 2–5 line plan, confirm, then build.
   - **Architectural:** New app, major feature, or unclear requirements → compare 2–3 approaches, write a **PRD Blueprint** (`references/prd-blueprint.md`), self-review for placeholders, and wait for user approval before coding.
3. **Engage Focus Lock:** Pin the approved goal and slice list so the assistant never drifts into unrequested refactors or side quests.

---

## 2. Anti-Half-Baked Execution & Clean Code (`Rule #16`)

Every slice must be **complete end to end**:
- Zero `// TODO`, `// implement later`, `... existing code ...`, or empty `onClick={() => {}}` stubs.
- **Clean Code (`references/quality-and-data-safety.md`):** Guard clauses / shallow nesting, DRY shared helpers, explicit error handling, safe incremental DB migrations, and atomic transactions.
- **UI/UX Craft (`references/design-and-architecture.md`):** WCAG AA contrast, responsive mobile-first layouts (`360px`–`1280px+`), semantic HTML, all 7 interactive states, zero generic "AI slop" gradients/clutter, and all **4 UI States** (Loading, Empty, Error, Success).

---

## 3. Confidence Labels

| English | Indonesian | Meaning |
|---|---|---|
| `[Certain]` | `[Pasti]` | Verified by running a command, reading project files, or checking official docs |
| `[Likely]` | `[Kemungkinan]` | Strong inference from code/errors, not yet run |
| `[Unsure]` | `[Belum yakin]` | Unverified across versions/environments; check before relying on it |

---

## 4. Evidence-Based Debugging & Change Audits

- **Debugging Protocol:** Read full error → Reproduce → Form **one** hypothesis → Make **one** change → Verify → If failed, **undo** before trying next hypothesis → Stop after 3 failures and step back.
- **Change & Audit Reports (`references/verification-checklist.md`):** Non-trivial tasks end with a structured file-by-file changelog, Quality/Design/Security audit table, verified command output, and a **Session Handoff** block for multi-session continuity.

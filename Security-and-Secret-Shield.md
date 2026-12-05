# Security, OWASP Defense & Secret Shield

## 1. 100% Plain Markdown Purity

Every file inside `skills/denvora-ai-skills/` is plain `.md` instruction text:
- **Zero executable scripts** inside the installed skill folder (enforced by CI via `scripts/validate-skill.py`).
- **Zero network requests or telemetry.**
- **100% human-auditable** before installation.

---

## 2. Secret & Privacy Protection Shield

Rule #13 in `SKILL.md` and `references/tool-orchestration.md` strictly enforce credential isolation:
- **Absolute Secret Blacklist:** Never read or forward `.env`, `.env.*`, `credentials.json`, `id_rsa`, `*.pem`, `*.key`, or token files into chat logs or external tool payloads.
- **Automatic Redaction:** Any API key, bearer token, or password encountered in logs or stack traces is masked immediately as `[REDACTED_SECRET]`.
- **No Environment Dumps:** Commands such as `printenv` or dumping `process.env` are blocked.
- **Local Privacy Boundary:** Confidential project configuration remains strictly on the user's machine.

---

## 3. OWASP Top 10 Coding Guards (`references/security-checklist.md`)

- **Access Control (Anti-IDOR):** Derive `userId`/role strictly from verified sessions; verify record ownership before reads, updates, or deletes.
- **Injection & Path Traversal:** Use parameterized/ORM queries only; reject unsanitized shell `exec`, `eval()`, raw HTML interpolation, and `../` path traversal.
- **Auth & SSRF Defense:** Hash passwords with `argon2`/`bcrypt`, validate URL fetches against internal IPs, apply `HttpOnly`/`SameSite` cookies, security headers, and rate limits.
- **Supply Chain Defense:** Verify every package on official registries before suggesting or installing.

# Welcome to the denvora-ai-skills Wiki

**denvora-ai-skills** is a universal open-source Agent Skill that turns AI coding assistants into careful, honest, Spec-Driven coding partners—designed especially for vibe coders, beginners, and small teams who cannot review every generated line manually.

---

## Quick Install

```bash
npx skills add ardenpratamamaskuri404/denvora-ai-skills
```

Works out of the box with **70+ coding agents** including Google Antigravity, Claude Code, **Kiro**, Cursor, Windsurf, OpenCode, GitHub Copilot, Cline, Roo Code, Codex, and Gemini CLI.

---

## Wiki Contents

- **[[Installation and Setup|Installation-and-Setup]]** — CLI, Kiro `.kiro/skills/`, manual rules, `.skill` upload, and GitHub Packages.
- **[[Workflow and PRD Blueprint|Workflow-and-PRD-Blueprint]]** — Prompt Refiner, Focus Lock, Reference Map, local-first checks, verified slices, and root-cause debugging.
- **[[Security and Secret Shield|Security-and-Secret-Shield]]** — 100% Plain Markdown guarantee, local-first tool policy, indirect prompt injection defense, Secret & Privacy Shield, and OWASP guards.
- **[[Roadmap and Versioning|Roadmap-and-Versioning]]** — Clean Semantic Versioning (`v0.1.0` → `v0.2.0` → `v0.2.1` → `v0.3.0` → `v0.3.1` → `v0.4.0` → `v0.5.0` → `v1.0.0`).

---

## Bahasa Indonesia

**denvora-ai-skills** membantu asisten coding AI bekerja lebih jujur, bertahap, dan aman:

- **Anti-halusinasi & Local-First:** AI memprioritaskan pemeriksaan file dan versi package lokal sebelum menyimpulkan, serta memberi label `[Belum yakin]` bila belum terverifikasi.
- **Blueprint PRD Otomatis:** Untuk aplikasi baru atau fitur besar, AI menyusun PRD dan membagi pekerjaan jadi langkah kecil (*slices*) sebelum mengedit kode.
- **Secret & Privacy Shield:** AI dilarang membocorkan file `.env`, API key, maupun `process.env` ke chat atau tool eksternal, serta menyensor kredensial menjadi `[REDACTED_SECRET]`.
- **Laporan Perubahan & Audit Jujur:** Setiap tugas diakhiri dengan ringkasan file berubah, cek keamanan/clean code, hasil verifikasi nyata, asumsi, dan langkah selanjutnya.

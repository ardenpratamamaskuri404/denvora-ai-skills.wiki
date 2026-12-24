# Installation and Setup

## 1. Skills CLI (Recommended)

Requires Node.js 18+:

```bash
# Auto-detect installed agents (project scope)
npx skills add ardenpratamamaskuri404/denvora-ai-skills

# Global install across all projects
npx skills add ardenpratamamaskuri404/denvora-ai-skills -g
```

Target a specific agent with `-a`:
- **Google Antigravity:** `-a antigravity`
- **Claude Code:** `-a claude-code`
- **Kiro (IDE & CLI):** `-a kiro`
- **Cursor:** `-a cursor`
- **Windsurf:** `-a windsurf`
- **OpenCode:** `-a opencode`
- **GitHub Copilot:** `-a github-copilot`

---

## 2. Kiro Native Configuration

Kiro supports both `.kiro/skills/` and `.kiro/steering/`:

1. Install directly with `npx skills add ardenpratamamaskuri404/denvora-ai-skills -a kiro` (or copy `skills/denvora-ai-skills/` into `.kiro/skills/denvora-ai-skills/`).
2. Optional steering pointer in `.kiro/steering/denvora.md`:
   ```markdown
   Always read and follow `.kiro/skills/denvora-ai-skills/SKILL.md` (and its linked files in `references/` when relevant) for all coding, planning, debugging, and verification tasks.
   ```

---

## 3. Claude Desktop / Web & Chat AIs

- **Claude Desktop / Web:** Download `denvora-ai-skills.skill` from [GitHub Releases](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases) and upload under **Settings → Skills**.
- **ChatGPT / DeepSeek / Web AIs:** Paste `skills/denvora-ai-skills/SKILL.md` or instruct the assistant to read it at the start of a new chat.

---

## 4. GitHub Packages (npm Registry)

Tagged releases publish `@ardenpratamamaskuri404/denvora-ai-skills` to GitHub Packages:

```bash
# 1. Authenticate in ~/.npmrc (replace YOUR_GITHUB_TOKEN with a classic PAT having read:packages)
#    @ardenpratamamaskuri404:registry=https://npm.pkg.github.com
#    //npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN

# 2. Install the package
npm install @ardenpratamamaskuri404/denvora-ai-skills
```

---

## 5. Update & Uninstall

```bash
npx skills update denvora-ai-skills
npx skills remove denvora-ai-skills
npx skills remove denvora-ai-skills -g
```

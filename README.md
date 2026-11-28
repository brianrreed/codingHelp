# React + TypeScript Quality Guardrails (`react-ts-quality-setup`)

An opinionated, cross-platform AI agent skill that sets up a new **React + TypeScript** project with strict automated guardrails—so non-programmers and solo builders can vibe-code with confidence without painting themselves into a corner.

---

## Why This Exists

AI coding agents write code fast, which also means they can create subtle bugs, tangled imports, and fragile apps just as fast. Long prompt files full of "please don't do X" rules get ignored as context grows.

This skill follows a simpler rule: **written rules guide, automated checks enforce.** 

Instead of hoping your AI remembers best practices, this skill configures your project so the tools themselves catch mistakes automatically:
- **One command (`npm run check`)** gives a clear pass/fail answer for types, linting, formatting, and tests.
- **Actionable error messages** tell the AI *how* to fix architectural mistakes whenever a rule breaks.
- **Deterministic hooks & gates** prevent broken code from being marked "done," committed to Git, or merged on GitHub.

---

## What Gets Set Up

| Layer | Tooling & Protection |
| :--- | :--- |
| **Framework & Compiler** | Vite + React + TypeScript with the **React Compiler** enabled by default |
| **Supply-Chain Security** | `.npmrc` configured with a 7-day minimum release age (`min-release-age=7`) and `ignore-scripts=true` |
| **Strict Type Safety** | `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, and zero `any` allowed |
| **Architecture Guardrails** | ESLint `no-restricted-imports` enforcing clean separation between `features/`, `components/`, and `lib/` |
| **Testing** | **Vitest** + **React Testing Library** (70% coverage threshold) + **Playwright** browser smoke test |
| **Cross-Platform Hooks** | Node.js (`.mjs`) Claude Code hooks for auto-formatting on save and blocking completion until `npm run check` passes |
| **Pre-Commit Gate** | **Husky** + **lint-staged** running ESLint and Prettier before every `git commit` |
| **Agent Instructions** | Concise `AGENTS.md` (compatible with Claude Code, Codex, Gemini CLI, and GitHub Copilot) + `CLAUDE.md` |
| **Solo-Friendly GitHub CI** | GitHub Actions workflow (SHA-pinned), Dependabot with 7-day cooldown, CodeQL, and solo-safe branch protection rules |

---

## Quick Start

### 1. Add the Skill to Your AI Tool

Download `SKILL.md` from this repository and place it in your agent's skills directory:

- **Claude Code (Global):** `~/.claude/skills/react-ts-quality-setup/SKILL.md`
- **Claude Code (Project-local):** `.claude/skills/react-ts-quality-setup/SKILL.md`
- **Gemini CLI / Codex / Other SKILL.md harnesses:** Place inside your configured skills folder or reference `SKILL.md` directly in your prompt.

### 2. Start a New Project

Open an empty folder in your terminal, launch your AI coding tool, and say:

> *"Use the react-ts-quality-setup skill to set up a new app."*

The agent will ask you **two quick questions**:
1. What do you want to call your project?
2. Will you be pushing this to GitHub?

From there, it scaffolds the app, configures all guardrails, verifies everything works, and hands you a plain-English summary of how to build safely.

---

## Day-to-Day Workflow

Once your project is set up, keep your workflow simple:

1. **Plan first:** For anything bigger than a small tweak, ask your AI for a plan before it writes code.
2. **Verify with one command:** Run `npm run check` (or let the automated hooks run it for you) to confirm types, lint rules, formatting, and tests all pass.
3. **Review with fresh eyes:** Before finishing a multi-file change, trigger the built-in `code-reviewer` subagent to audit the diff against `AGENTS.md`.
4. **Never weaken the rules:** If the AI hits a TypeScript or lint error, instruct it to fix the root cause—never disable rules or lower thresholds to get a green checkmark.

---

## Compatibility

- **Operating Systems:** Windows, macOS, and Linux (all automation hooks use cross-platform Node.js `.mjs` scripts).
- **AI Tools:** Built with open `AGENTS.md` standards for **Claude Code**, **OpenAI Codex**, **Google Gemini CLI**, and **GitHub Copilot**, with native hooks and subagent support for Claude Code.
- **Node / npm:** Requires Node.js LTS and `npm` 11.10+ (for `min-release-age` supply-chain protection).

---

## License

MIT — Free to use, fork, and adapt for your own projects.

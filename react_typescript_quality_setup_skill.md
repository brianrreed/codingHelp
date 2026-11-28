---
name: "react-ts-quality-setup"
description: "Set up a new React + TypeScript project with strict quality guardrails: strict TS, ESLint/Prettier, Vitest, AGENTS.md, AI agent hooks, pre-commit checks, and CI."
---

# React + TypeScript project with quality guardrails

Principle: written rules guide, automated checks enforce. Every rule that a tool can check goes into a tool (TypeScript, ESLint, tests, hooks, CI). The rules file holds only what a tool can't check, and stays short. The person may not be a programmer, so explain each step in one plain sentence as you go, and make `npm run check` the single pass/fail answer.

This setup follows the guidance Anthropic, OpenAI, Google and Microsoft/GitHub give for agent-written code:
- A short, shared AGENTS.md that works as a map.
- Automatic gates.
- A reviewer that isn't the author.
- Checking the running app, not just the tests.
- Locked-down dependencies and branches.

## 0. Ask first (one short message)
Ask only two simple questions so the person isn't overwhelmed:
1. **Project name and folder** (where should we put it?).
2. **Will it live on GitHub?** (This decides whether to add automated cloud checks and AI pull-request review.)

Use sensible defaults for everything else without asking:
- **Package manager:** `npm`
- **React Compiler:** Enabled (optimizes performance automatically)
- **End-to-end browser tests (Playwright):** Included (essential for verifying the running app visually)
- **Supply-chain protection:** Enabled (blocks brand-new, potentially unsafe packages)

Library versions and config formats change. Before writing configs, check the current docs or the versions the template installs, and adapt the snippets below if an API has moved. Never pin to a version from memory. Make sure the installed TypeScript version is one that typescript-eslint supports (check its peer dependencies).

## 1. Scaffold from the standard template
```bash
npm -v   # supply-chain settings below need npm 11.10+; upgrade npm if older
npm create vite@latest <name>   # choose React + TypeScript; pick the React Compiler variant
cd <name>
git init
```
If create-vite offers no compiler variant, follow react.dev's React Compiler installation page for Vite. Keep the template's structure. Use `src/components`, `src/features/<feature>`, `src/lib`, `src/test`.

## 2. Lock down dependencies (supply-chain protection)
Create `.npmrc` before installing anything else:
```ini
min-release-age=7
ignore-scripts=true
```
- `min-release-age=7` refuses package versions published in the last 7 days. Most malicious releases are caught and pulled within that window.
- `ignore-scripts=true` stops dependencies from running code at install time, which is the main way these attacks get in.
  - Because `ignore-scripts=true` skips automatic post-install steps, explicitly run `npx husky` (step 9) and `npx playwright install` (step 5) when setting up those tools.
  - If another package genuinely needs its install script later, say which one and why, and ask the person before allowing it.
- With pnpm, use `minimumReleaseAge: 10080` (minutes); pnpm 11 has a 1-day default.

Then run `npm install`. Always commit `package-lock.json`. CI uses `npm ci`, never `npm install`.

## 3. Strict TypeScript
In `tsconfig.app.json` (and `tsconfig.node.json` where it applies), make sure `compilerOptions` include:
```json
"strict": true,
"noUncheckedIndexedAccess": true,
"noImplicitOverride": true,
"noFallthroughCasesInSwitch": true,
"noUnusedLocals": true,
"noUnusedParameters": true,
"exactOptionalPropertyTypes": true
```

## 4. Linting and formatting
Install:
```bash
npm i -D typescript-eslint eslint-plugin-react-hooks@latest eslint-plugin-jsx-a11y eslint-config-prettier prettier
```
Extend the template's `eslint.config.js` (keep its React Refresh setup):
- `tseslint.configs.strictTypeChecked` and `stylisticTypeChecked` instead of `recommended`
- `languageOptions.parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname }`
- `reactHooks.configs.flat.recommended`. This includes the React Compiler lint rules, which catch code that breaks the Rules of React. They work even with the compiler turned off.
- `jsxA11y.flatConfigs.recommended`
- `eslint-config-prettier` last, so formatting never conflicts with linting
- Ignore `dist`, `coverage`, `playwright-report`
- Extra rules: `"@typescript-eslint/no-explicit-any": "error"`, `"@typescript-eslint/consistent-type-imports": "error"`, `"max-lines": ["warn", 300]`, `"complexity": ["warn", 15]`

**Architecture rules with fix-it messages.** Lint errors are what the agent reads when something fails, so write each message as an instruction for fixing it. Add `no-restricted-imports` blocks that enforce the folder layers:
```js
{
  files: ['src/components/**'],
  rules: { 'no-restricted-imports': ['error', { patterns: [{
    group: ['**/features/**'],
    message: 'Shared components must not import feature code. Pass the data in as props, or move the shared piece into src/components or src/lib.',
  }] }] },
},
{
  files: ['src/lib/**'],
  rules: { 'no-restricted-imports': ['error', { patterns: [{
    group: ['**/components/**', '**/features/**'],
    message: 'src/lib is for plain helpers with no UI. Move UI code to src/components, or move this helper into the feature that uses it.',
  }] }] },
},
{
  files: ['src/features/**'],
  rules: { 'no-restricted-imports': ['error', { patterns: [{
    group: ['**/features/*/*', '!**/features/*/index'],
    message: 'Import another feature only through its index.ts. If you need something it does not export, add the export there, or move the shared code to src/lib.',
  }] }] },
},
```
Adjust the patterns if a check shows they block a feature's imports of its own files.

Add `.prettierrc` with `{ "singleQuote": true, "semi": false }` (or the person's preference) and a `.prettierignore` that covers build outputs.

## 5. Tests
```bash
npm i -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event @vitest/coverage-v8
```
In `vite.config.ts`, add a `test` block:
- `environment: 'jsdom'`
- `setupFiles: './src/test/setup.ts'`
- coverage with provider `v8` and starting thresholds of 70% (lines, functions, branches, statements)

`src/test/setup.ts` imports `@testing-library/jest-dom/vitest`. Add `"types": ["vitest/globals", "@testing-library/jest-dom"]`, or import from `vitest` explicitly. Replace the template's demo with one small component and a real test for it.

Set up Playwright for visual smoke tests:
- Run `npm init playwright@latest` (choose TypeScript, `e2e` folder, no GitHub Actions workflow since step 10 creates a unified one).
- Run `npx playwright install chromium` (required because `.npmrc` has `ignore-scripts=true`).
- Keep one smoke test that loads the home page and saves a screenshot.
- Add a `"test:e2e": "playwright test"` script to `package.json`. Leave it out of `check` so fast feedback stays quick.

## 6. One command that decides "done"
In `package.json` scripts:
```json
"typecheck": "tsc -b",
"lint": "eslint . --max-warnings=0",
"format": "prettier --write .",
"format:check": "prettier --check .",
"test": "vitest run",
"test:watch": "vitest",
"test:coverage": "vitest run --coverage",
"check": "npm run typecheck && npm run lint && npm run format:check && npm run test:coverage"
```

## 7. Rules files: AGENTS.md as a short map, CLAUDE.md on top
AGENTS.md is the shared format: Codex, GitHub Copilot and Gemini CLI can all read it, and Claude Code reads it through CLAUDE.md. Keep it under about 100 lines and use it as a table of contents. Detail lives in `docs/` and is read only when relevant.

Create `AGENTS.md`:
```markdown
# Agent guide

## Commands
- `npm run dev`: run the app
- `npm run check`: types + lint + format + tests with coverage. Definition of done.
- `npm run test:e2e`: browser smoke test

## Definition of done
- `npm run check` passes with zero errors and zero warnings.
- Changed behavior has tests that follow docs/testing.md.
- UI changes were checked in the running app, with a screenshot shown.
- Show evidence (command and result, or screenshot); don't just say it works.

## Never, without asking first
- Use `any`, `as` casts to silence errors, `@ts-ignore`, `@ts-expect-error`, or `eslint-disable`.
- Edit lint, TypeScript, Prettier, Vitest, npm or CI config, or lower coverage thresholds.
- Add a dependency, or change or delete existing tests to make them pass.

## Where things live (details: docs/architecture.md)
- `src/features/<feature>/`: feature code; other features import it only via its index.ts
- `src/components/`: shared UI, no feature imports
- `src/lib/`: plain helpers, no UI

## Conventions
- Function components and hooks only. One component per file, PascalCase file names.
- Keep components under ~200 lines; extract hooks and subcomponents.
- Handle loading, empty and error states for anything async.
- Accessible by default: semantic HTML, labels on inputs, alt text on images.

## Workflow
- Plan first for multi-file changes: approach and files, then wait for approval. Write larger plans to docs/plans/<name>.md.
- Work in small steps; run `npm run check` after each.
- Fix root causes; never suppress an error to get past it.

## More detail
- docs/testing.md: how to write tests here
- docs/review.md: what a reviewer checks
- docs/architecture.md: layers and why

## Keeping this file useful
- Add a rule only after the same mistake happens twice. First ask whether a lint rule could catch it instead.
- Delete any line that the agent already follows without being told.
```

Create `CLAUDE.md`:
```markdown
@AGENTS.md

## Claude Code specifics
- Before calling a multi-file change done, run the code-reviewer subagent (or /code-review) and fix blocking findings.
- For UI changes, run /verify or open the page in the browser and show a screenshot.
```

Create the docs, each short:
- `docs/testing.md`
  - Test what the user sees, using React Testing Library queries by role or label.
  - Assert specific values, not just that something rendered.
  - One behavior per test.
  - Don't change existing tests unless the behavior is meant to change.
  - For bigger features, write and commit the tests first, then the code that makes them pass. A separate session for the tests is better.
- `docs/review.md`
  - Report only: bugs, unmet requirements, missing tests for changed behavior, broken AGENTS.md rules, security problems (unsafe HTML, secrets, unvalidated input).
  - Don't report style preferences or speculative hardening.
- `docs/architecture.md`: the three layers, what may import what, and why.
- `docs/plans/`: empty folder with a `.gitkeep`.

## 8. Cross-platform hooks, reviewer and permissions
Use Node.js (`.mjs`) scripts for Claude Code hooks so they work identically on Windows, macOS, and Linux without needing bash or `chmod`.

Create `.claude/hooks/format-file.mjs` (formats each file right after Claude edits it):
```javascript
import { execFileSync } from 'node:child_process';
import fs from 'node:fs';

let input = '';
try {
  input = fs.readFileSync(0, 'utf8');
} catch {
  process.exit(0);
}

let file = '';
try {
  file = JSON.parse(input)?.tool_input?.file_path ?? '';
} catch {
  process.exit(0);
}

if (!file) process.exit(0);

const npx = process.platform === 'win32' ? 'npx.cmd' : 'npx';
const run = (args) => {
  try {
    execFileSync(npx, args, { stdio: 'ignore' });
  } catch {
    // Ignore formatting errors on incomplete files; stop-check will catch them later
  }
};

if (/\.(ts|tsx|js|jsx)$/.test(file)) {
  run(['prettier', '--write', file]);
  run(['eslint', '--fix', file]);
} else if (/\.(json|css|md|html)$/.test(file)) {
  run(['prettier', '--write', file]);
}
```

Create `.claude/hooks/stop-check.mjs`, which won't let Claude call the work done while checks fail. Claude Code itself ends the turn after several consecutive blocks (8 at the time of writing), so the hook needs no loop guard of its own, and Claude gets several attempts to fix the failure:
```javascript
import { execSync } from 'node:child_process';
import fs from 'node:fs';

const logPath = '.claude/last-check.log';

try {
  const output = execSync('npm run check --silent', {
    encoding: 'utf8',
    stdio: ['ignore', 'pipe', 'pipe'],
  });
  fs.writeFileSync(logPath, output);
  process.exit(0);
} catch (err) {
  const combined = `${err.stdout ?? ''}\n${err.stderr ?? ''}`.trim();
  fs.writeFileSync(logPath, combined);
  const lines = combined.split(/\r?\n/).slice(-80).join('\n');
  console.error(
    'npm run check is failing. Fix the root cause (don\'t suppress or edit config), then finish:\n' +
      lines
  );
  process.exit(2);
}
```
Add `.claude/last-check.log` to `.gitignore`.

Create `.claude/agents/code-reviewer.md` (an independent reviewer in a fresh context):
```markdown
---
name: code-reviewer
description: Reviews the current diff against AGENTS.md and docs/review.md. Use before calling any multi-file change done.
tools: Read, Grep, Glob, Bash
---
You review a change you did not write. Run `git diff` and `git diff --staged`, then read AGENTS.md and docs/review.md.
Report only what docs/review.md lists: bugs, unmet requirements, missing tests for changed behavior, broken AGENTS.md rules, security problems.
Do not report style preferences, hypothetical edge cases that can't happen, or extra hardening.
For each finding give file:line, the problem, and a suggested fix. If there is nothing blocking, say "No blocking issues."
```

Create `.claude/settings.json`:
```json
{
  "permissions": {
    "ask": [
      "Edit(eslint.config.js)", "Edit(tsconfig*.json)", "Edit(vite.config.ts)",
      "Edit(.prettierrc)", "Edit(.npmrc)", "Edit(.github/**)", "Edit(.claude/**)", "Edit(.husky/**)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write|MultiEdit", "hooks": [{ "type": "command", "command": "node .claude/hooks/format-file.mjs" }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "node .claude/hooks/stop-check.mjs", "timeout": 300 }] }
    ]
  }
}
```
Check the current Claude Code docs for the hooks, subagent and permissions formats, and for the Stop-hook block cap, and adjust if anything has changed.

## 9. Pre-commit gate
```bash
npm i -D husky lint-staged
npx husky init
node -e "require('node:fs').writeFileSync('.husky/pre-commit', 'npx lint-staged\n')"
npx husky   # needed because ignore-scripts skips the automatic prepare step
```
In `package.json`:
```json
"lint-staged": {
  "*.{ts,tsx}": ["eslint --fix --max-warnings=0", "prettier --write"],
  "*.{json,css,md,html}": ["prettier --write"]
}
```
Tell the person that anyone who clones the repo runs `npx husky` once.

## 10. GitHub: CI, code scanning, review and branch rules (if on GitHub)
**Pin actions to commit SHAs**, not tags, because a hacked action can re-point a tag. Look up each action's current release SHA (for example `gh api repos/actions/checkout/commits/<tag> --jq .sha`) and write it as `uses: actions/checkout@<sha> # <tag>`.

`.github/workflows/ci.yml`:
```yaml
name: CI
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha> # v4
      - uses: actions/setup-node@<sha> # v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci
      - run: npm run check
      - run: npm run build
```

`.github/dependabot.yml`, for weekly grouped updates with a cooldown that matches `.npmrc` (security fixes still arrive right away). Check the current Dependabot docs for the `cooldown` option:
```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule: { interval: weekly }
    cooldown: { default-days: 7 }
    groups:
      minor-and-patch: { update-types: [minor, patch] }
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
```

**Code scanning.** Turn on CodeQL for JavaScript/TypeScript, using GitHub's default setup in the repo's code security settings or a CodeQL workflow with SHA-pinned actions.

**CODEOWNERS.** Create `.github/CODEOWNERS` so GitHub auto-requests the person on PRs (helpful for tracking, without blocking solo merges):
```
*                @<owner>
/.github/        @<owner>
eslint.config.js @<owner>
```

**AI review on every pull request.**
- Offer to set up Claude Code's GitHub integration (`/install-github-app` in Claude Code), with docs/review.md as the review rules.
- If they also use Copilot or Gemini Code Assist review, they can follow the same files: Copilot reads AGENTS.md, and Gemini reads `.gemini/styleguide.md`, which can point to docs/review.md.

**Branch ruleset for `main` (configured for solo developers).** Tell the person to turn these on, or offer to create them with `gh` after they confirm:
- Require a pull request before merging (set required approvals to **0**, because GitHub blocks solo developers from approving their own PRs; AI review and CI act as the gatekeepers).
- Require the CI `check` job to pass.
- Require code scanning results to pass.
- Block force pushes.

AI-written changes go through the same automated gates as human ones without locking a solo builder out of their own repo.

## 11. Verify before saying done
1. Run `npm run check` and `npm run build`; both must pass.
2. Prove the guardrails work, undoing each change afterwards:
   - add `const x: any = 1` to a file and confirm `npm run lint` fails;
   - make `src/components/` import from `src/features/` and confirm the architecture rule fails with its fix-it message;
   - break a test and confirm `npm run check` fails (which proves the Stop hook will block an unfinished turn).
3. Start `npm run dev`, open the page, and take a screenshot as evidence, then run `npm run test:e2e`.
4. Run the code-reviewer subagent on the setup diff.
5. Make the first commit so the pre-commit hook runs.

## 12. Hand-off summary for the person
In plain words, tell them:
- `npm run check` is the one pass/fail answer.
- How it's enforced: the AI can't finish while checks fail, git won't commit failing code, and on GitHub nothing merges to `main` without passing CI and code scanning on a pull request.
- AGENTS.md is the shared rules file for any AI tool. Keep it short, and add a rule only after a mistake repeats.
- For anything bigger than a small fix, ask the AI for a plan, then have the code-reviewer check the work before accepting it.
- New package versions wait 7 days before install, to avoid poisoned releases.
- Keeping quality up over time:
  - Never loosen a rule to get past an error.
  - Raise coverage thresholds over time.
  - Turn repeated mistakes into lint rules first, AGENTS.md lines second.
  - Prune AGENTS.md/CLAUDE.md now and then (`/doctor` in Claude Code suggests cuts).
  - Review Dependabot updates weekly.
  - Do a monthly pass: `npx knip` for dead code, and a Claude tech-debt review.
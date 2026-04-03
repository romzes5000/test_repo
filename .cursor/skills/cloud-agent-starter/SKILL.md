# Cloud Agent Starter Skill (Minimal)

Use this skill first when you start work in this repository.

## 0) Current repository reality (important)

- Current codebase is minimal: only `README.md` exists at repo root.
- There is no runnable app, no test suite, and no known feature-flag system yet.
- Immediate practical action is a **repo smoke check**, then expand this skill as new code lands.

## 1) 60-second bootstrap (run immediately)

From repo root:

1. Confirm branch and workspace health:
   - `git status --short --branch`
2. Confirm what is actually in the repo:
   - `ls -la`
   - `rg "."`
3. Confirm GitHub auth for PR/CI inspection:
   - `gh auth status`

If outputs still show only `README.md`, skip app startup attempts and move to task-specific work.

## 2) Codebase areas and practical workflows

Organize work by area. If an area does not exist yet, skip it.

### A) Repository root (`/`)

Use for baseline sanity and documentation-only changes.

Practical run flow:

1. `git status --short --branch`
2. `rg "."`
3. Open `README.md` first for any local instructions.

Testing workflow:

1. Re-run `git status --short`.
2. Verify modified docs/metadata paths exist.
3. If only docs changed, no app runtime test is required.

### B) Backend/API area (expected paths: `backend/`, `api/`, `server/`)

When these folders appear, use this order:

1. Install dependencies using the detected package manager (`npm`, `pnpm`, `yarn`, `pip`, etc.).
2. Configure runtime env from `.env.example` if present.
3. Start service in dev mode (`npm run dev`, `python -m ...`, etc.).

Auth/login setup:

1. Prefer non-interactive env-based auth in Cloud (tokens/secrets).
2. Validate auth with a lightweight endpoint call (`/health`, `/me`) if available.
3. If interactive login is unavoidable, document exact workaround in this skill after discovery.

Feature flags:

1. Check for flag sources in `config`, env vars, or startup args.
2. For deterministic tests, force explicit values in env (for example `FEATURE_X=true/false`).
3. Record default and override behavior in commit notes.

Testing workflow:

1. Run the smallest high-signal backend test target first.
2. Run one happy-path request and one disabled-flag request.
3. Capture command output proving the changed path executed.

### C) Frontend/Web area (expected paths: `frontend/`, `web/`, `app/`)

When these folders appear, use this order:

1. Install frontend dependencies.
2. Start dev server (`npm run dev` or equivalent).
3. Open app and validate the changed flow manually.

Auth/login setup:

1. Prefer test/staging credentials from env vars.
2. If SSO is required, use mocked/dev auth mode when available.
3. Never hardcode credentials in repo files.

Feature flags:

1. Locate where flags are read (env, remote config, local storage).
2. Test both ON and OFF states for changed UI.
3. Keep screenshots/video only for successful paths.

Testing workflow:

1. Run targeted UI/unit tests for touched components.
2. Perform manual happy-path and one edge-case path.
3. If UI changed, include visual proof artifacts.

### D) Jobs/workers/scripts area (expected paths: `worker/`, `jobs/`, `scripts/`)

Practical run flow:

1. Identify entry command for the specific job.
2. Run with a minimal local fixture/input.
3. Confirm logs indicate completion and expected side effects.

Testing workflow:

1. Execute one deterministic fixture-based run.
2. Validate output files or emitted logs.
3. Re-run once to ensure stable behavior.

## 3) Fast troubleshooting checklist

- Command not found: verify package manager/runtime is installed in Cloud image.
- Missing env var: inspect `.env.example`, CI config, and README.
- Service starts but feature not visible: verify flag source and explicit overrides.
- Tests flaky: reduce scope to smallest failing target, then re-expand.

## 4) How to keep this skill current (required maintenance loop)

Whenever you discover new runbook knowledge (new startup command, login trick, mock flag path, or stable test shortcut), update this skill in the same branch:

1. Add the new knowledge under the correct area section.
2. Keep instructions command-first and copy/paste ready.
3. Prefer concrete examples over generic advice.
4. Remove stale steps immediately when they stop working.
5. In PR description, include a one-line note: "Starter skill updated with new run/test knowledge."

This file should stay minimal, practical, and execution-focused for the next Cloud agent.

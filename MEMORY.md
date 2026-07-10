# MEMORY.md

Single source of truth for this project's context, decisions, and history. Read at the start of work; update after every significant action.

## Project Overview & Goals

- Repo: [mimonsanning/starter-readme](https://github.com/mimonsanning/starter-readme) (public).
- Purpose: a minimal starter repo created as a first hands-on exercise in the GitHub PR workflow (branch → commit → push → PR).
- No application code yet — currently documentation only.

## Current Architecture & Tech Stack

- No runtime/application stack yet. Content is limited to Markdown documentation.
- Version control: Git, hosted on GitHub, authenticated locally via GitHub CLI (`gh`).

## Key Decisions & Rationale

- **Repo-local git identity**: `user.name`/`user.email` set at the repo level (not global) using the GitHub-provided noreply address (`133149637+mimonsanning@users.noreply.github.com`) instead of the account's real email, to avoid leaking a personal address in public commit history.
- **Public repo**: created as public since it's a learning/starter project with no sensitive content.
- **Branch-per-change workflow**: every change (including this file) goes through a feature/chore branch and a PR rather than direct commits to `main`, to build good habits early.
- **Subagent collaboration model for non-trivial work**: for any task beyond a trivial one-line change, reason through it via five conceptual roles before/while acting — Architect (structure/patterns/scalability), Security (reviews every change for security implications, suggests hardening), Implementation (writes the code per the Architect's design), Reviewer/QA (critiques for bugs, security, maintainability, adherence to conventions), and Memory Keeper (keeps this file accurate and current). This is an internal reasoning discipline, not separate literal processes.

## Errors & Resolutions

- **2026-07-10** — `gh repo create ... --push` failed with "current directory is not a git repository" when run from a PowerShell session.
  - **Root cause**: `git` was not on PATH in that PowerShell session (GitHub CLI shells out to `git` to detect a repo); `git` was only resolvable in the Bash tool's environment.
  - **Resolution**: ran `gh` commands from the Bash environment instead (where `git` is on PATH), invoking `gh.exe` by full path since `gh` itself wasn't yet on Bash's PATH either (fresh install, PATH not refreshed in the running session).
  - **Lesson learned**: on this machine, newly-installed CLI tools (via winget) may not be visible in already-open shell sessions. When a tool "isn't found" right after install, check installation succeeded (`winget list`) before assuming failure, and prefer invoking by full path or from a shell environment known to have the right PATH.

## Security Posture & Known Risks

- No secrets, credentials, or API keys are present in this repo.
- GitHub CLI auth token is stored via the OS keyring (not in a plaintext file in this repo).
- Repo is public — anything committed here should be treated as world-readable; never commit real personal data or credentials.
- No dependencies, no external input handling, no auth/session logic yet — OWASP-type concerns are not yet applicable but must be revisited once any application code is added.

## Open Tasks / TODOs / Known Issues

- [PR #1](https://github.com/mimonsanning/starter-readme/pull/1) (`docs/expand-readme`) is open, adding "Getting Started" and "License" sections to the README — awaiting review/merge.
- README's License section is a placeholder ("No license specified yet") — an actual LICENSE file/choice is still needed.
- This `MEMORY.md` itself is being introduced via its own PR (`chore/add-memory-md`) rather than committed directly to `main`.

## Important Code Patterns & Conventions

- One logical change per branch/PR; branch names use `type/short-description` (e.g. `docs/expand-readme`, `chore/add-memory-md`).
- Non-trivial changes are worked through the Architect → Security → Implementation → Reviewer/QA → Memory Keeper subagent model described above before being considered done.
- Commits authored with Claude Sonnet 5 include a `Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>` trailer.
- No application code conventions yet — to be defined once real code is introduced.

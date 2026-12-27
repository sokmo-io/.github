# Contributing to Sokmo

Thank you for helping. Sokmo manages real servers as root, so we care about two things above all: changes
that are safe, and changes that are tested.

## Before you start

- **Bugs:** open an issue with the bug template. Include the panel commit, `sokmo-agent version`, the Ubuntu
  release, and the steps to reproduce.
- **Ideas and questions:** start a discussion first, especially for anything large, so we can agree on the
  approach before you write code.
- **Security problems:** never in a public issue. Report them privately; see the
  [security policy](https://github.com/sokmo-io/sokmo/security/policy).

## Set up

Requirements: Rust (stable), Node.js with npm, and PostgreSQL.

```shell
git clone https://github.com/sokmo-io/sokmo.git
cd sokmo
cp .env.example .env          # set DATABASE_URL to your local PostgreSQL
npm install
cargo run -- key:generate
cargo run -- migrate
cargo run -- db:seed          # optional demo data
npm run dev                   # server, queue worker and Vite
```

The panel is built with [Laravel for Rust](https://github.com/laravel/rust-framework) and Inertia React.
`AGENTS.md` in the repository describes the layout and conventions; it is written for coding agents but is
a good map for people too.

## Make the change

- Match the patterns of the files around your change. Keep handlers small and resource-shaped, and prefer
  clear names over layers of abstraction.
- Anything that runs on a server (scripts in `ops/`, the agent in `crates/sokmo-agent`) must stay idempotent
  and must not widen what the panel can do as root. Explain the security impact in the pull request.
- Add or update tests for the behaviour you change: HTTP feature tests for handlers, direct tests for jobs
  and the engine, and Vitest tests for the frontend.
- UI changes: check them on a phone and a desktop, in light and dark, and attach screenshots.

## Code practice

The same in every Sokmo repository. SOLID, DRY, KISS and clean code, as far as they make the next change easier and no further.

**How code is written**

- **One responsibility.** A file, a component, a module and a function each have one reason to change. No god files and no god components.
- **One place for a rule.** One function decides, and everything else asks it. Code that only looks alike may stay apart.
- **Dependencies go one way.** What decides knows nothing of what shows it or sends it.
- **Wrong states cannot be written.** Types and enums instead of texts, positions in a list or several flags.
- **Derive, do not copy.** What follows from other state is calculated, and what one answer needs twice is read once.
- **An error is never a good answer.** What cannot be read is unknown. One failure does not stop unrelated work.
- **No layer without a need.** No wrapper, option or abstraction for a later day.
- **Look first.** Use the part that is there, and name and place a new one like its neighbours.

**How code is changed**

- Every change belongs to an issue, and a pull request has one topic. A bug gets its issue before its repair.
- A repair comes with a test that fails without it.
- Before you add to a part that is already large, split it first, in a change of its own. Split by responsibility, never to get under a number.
- Moving code changes no behaviour. The old tests pass unchanged, and what people see or measure is compared before and after.
- Run every check of CI before a push and look at its exit code. A warning is a failure.
- A second reader reviews the change before the merge. Each finding is checked in the code before it is repaired or refused.
- The documentation and the changelog change together with the code.

## Check it

CI runs all of these; please run them before you open a pull request:

| Check | Command |
|---|---|
| Rust format | `cargo fmt --all --check` |
| Rust lint | `cargo clippy --workspace --all-targets -- -D warnings` |
| Rust tests | `cargo test --workspace` (needs PostgreSQL) |
| Frontend types | `npm run types:check` |
| Frontend lint and format | `npm run check` |
| Frontend tests | `npx vp test run` |
| Server scripts | `shellcheck ops/**/*.sh` |

## Issues, changelog and releases

- Every change starts from an issue with a milestone (`v0.1`, `v0.2`, …) and an `area:` label. It is tracked on
  the [roadmap board](https://github.com/orgs/sokmo-io/projects/2).
- Reference the issue in commits and pull requests: `Refs #12` while working, `Closes #12` when it is done.
- Add user-visible changes to `## [Unreleased]` in `CHANGELOG.md`, in plain words.
- A new `sokmo-agent` version needs its own entry under `## sokmo-agent` (CI checks this) and a GitHub release
  on its `agent-vX.Y.Z` tag. Panel releases are tagged `vX.Y.Z`, with notes taken from the changelog.

## Commits and pull requests

- Commit titles are short and typed: `feat: …`, `fix: …`, `docs: …`, `refactor: …`, `test: …`. Add a body
  that says *why* when it is not obvious.
- One topic per pull request. Fill in the template: what changed, how you tested it, screenshots for UI,
  and any security notes.
- A maintainer reviews every change. First-time contributors' CI runs start after a maintainer approves them.

By contributing you agree that your contribution is licensed under the MIT licence of the project, and you
agree to follow the [code of conduct](CODE_OF_CONDUCT.md).

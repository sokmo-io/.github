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

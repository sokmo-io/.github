# Contributing to Sokmo

Thank you for helping. Sokmo manages real servers as root, so we care about two things above all: changes
that are safe, and changes that are tested.

This guide says what a change must be like, in every Sokmo repository. [The workflow](WORKFLOW.md) shows the steps in
their order, from the issue to the merge.

`AGENTS.md` in a repository adds its commands and what is special
there. It is written for coding agents too, and you answer for a change that a tool wrote as for your own.

## What a pull request needs

A pull request is merged when all of this is true. Otherwise it goes back with the point that is missing.

1. It belongs to an issue, and it has one topic.
2. It follows the [code practice](#code-practice) below, and it looks like the code around it.
3. It has tests for what it changes. A repair has a test that fails without it.
4. Every check of CI passes. No limit is raised, and no test or check is turned off to get there.
5. The template is filled in, with pictures for a changed screen and a note on security.
6. A maintainer has reviewed it.

For a large change, agree on the approach in the issue before you write code.

## Before you start

- **Bugs:** open an issue with the bug template. Include the panel commit, `sokmo-agent version`, the Ubuntu
  release, and the steps to reproduce.
- **Ideas and questions:** start a discussion first, especially for anything large, so we can agree on the
  approach before you write code.
- **Security problems:** never in a public issue. Report them privately; see the
  [security policy](https://github.com/sokmo-io/sokmo/security/policy).

## Set up

Requirements: Rust 1.99 or later, Node.js 24.11 (or 26 and later) with npm, and PostgreSQL.

```shell
git clone https://github.com/sokmo-io/sokmo.git
cd sokmo
cp .env.example .env          # set DATABASE_URL to your local PostgreSQL
npm install
cargo run -- key:generate
cargo run -- migrate
cargo run -- db:seed          # optional demo data
npm run dev                   # server, queue workers and Vite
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
- **Few ways through one part.** When a function has many branches, its decisions move into small functions with a name. A plain table of cases may be long.
- **Look first.** Use the part that is there, and name and place a new one like its neighbours.

**How code is changed**

- The steps and their order, from the issue to the merge, are in [How a change gets into main](https://github.com/sokmo-io/.github/blob/main/WORKFLOW.md).
- Every change belongs to an issue, and a pull request has one topic. A bug gets its issue before its repair.
- A repair comes with a test that fails without it.
- Before you add to a part that is already large, split it first, in a change of its own. Split by responsibility, never to get under a number.
- Moving code changes no behaviour. The old tests pass unchanged, and what people see or measure is compared before and after.
- Run every check of CI before a push and look at its exit code. A warning is a failure.
- An exception from a check says why, beside it, and is as narrow as it can be. A rule that is off for everything says why too.
- A second reader reviews the change before the merge. Each finding is checked in the code before it is repaired or refused.
- The documentation and the changelog change together with the code.

**What is tested**

- Tests check what the program does for the person or program that uses it, not how it is built inside.
- Input from outside is tested with wrong, very large and hostile values. It never causes a crash or a wait without end.
- A test does not depend on the clock, on the order of tests or on another service. One that fails now and then is a bug with its own issue.
- No test is removed, skipped or loosened to get a change through. When behaviour goes away, its test goes with it, and the pull request says so.

**What stays safe**

- No password, key, token, customer data, private project or real server address in code, tests, pictures, issues or logs. Examples use `example.com` and the addresses reserved for documentation.
- Every action checks on the server who may do it. Hiding a button is not a check.
- Input never becomes part of a command, a query, a path or a page without the safe way that the framework or the language offers.
- A change gives no program more rights than it needs. A weakness is reported privately, never in an issue.
- A step that can stop in the middle can run again without harm. What cannot be undone is asked first and says what will be lost.
- A new dependency needs a reason in the pull request, a licence that fits MIT, and care from its owners. A few lines of our own are often better.

**What people see**

- Every screen has the same look and uses the shared components. It works on a phone and a desktop, with the keyboard, in light and dark, and with long names and long lists.
- A message says what happened, then one thing to do.
- Text is plain, exact and true today. A number names its measure and can be checked.

**How CI stays fast**

- No test and no check is left out to save time. What is done twice is taken away.
- One build serves every job that needs the same program. A job whose setup takes longer than its work is joined with others.
- Measure the last runs before and after a change of CI: the wait, the machine minutes and the job that ends last. What is not faster is taken out again.
- A list of tests comes from the folder, so a new test runs by itself. A run counts only when every part says that it finished.
- Small changes that belong together share a pull request, because each one pays for a whole run.

## Check it

CI runs these in the panel's repository; please run them before you open a pull request. The other repositories
list theirs in `AGENTS.md`.

| Check | Command |
|---|---|
| Rust format | `cargo fmt --all --check` |
| Rust lint | `cargo clippy --workspace --all-targets --locked -- -D warnings` |
| Rust tests | `cargo test --workspace --locked` (needs PostgreSQL) |
| Frontend types | `npm run types:check` |
| Frontend lint and format | `npm run check` |
| Nothing large grows | `node scripts/check-size.mjs` |
| No function gets more complicated | `node scripts/check-ways.mjs pages` and `node scripts/check-ways.mjs rust` |
| The documentation fits the repository | `node scripts/check-docs.mjs` |
| Frontend tests | `npx vp test run` |
| Frontend build | `npm run build` |

CI also tests the installer, the restore of a backup and the server scripts. Run the script in `scripts/` that
belongs to what you change.

## Issues, changelog and releases

- Every change starts from an issue with a milestone, such as `v0.3`, and an `area:` label. It is tracked on
  the [roadmap board](https://github.com/orgs/sokmo-io/projects/2).
- Reference the issue in commits and pull requests: `Refs #12` while working, `Closes #12` when it is done.
- Add user-visible changes to `## [Unreleased]` in `CHANGELOG.md`, in plain words.
- A new `sokmo-agent` version needs its own entry under `## sokmo-agent` (CI checks this) and a GitHub release
  on its `agent-vX.Y.Z` tag. Panel releases are tagged `vX.Y.Z`, with notes taken from the changelog.

## Commits and pull requests

- A commit title is short and says what changes, such as `Let one failure hold up nothing else`. Add a body
  that says *why* when it is not obvious.
- One topic per pull request. Fill in the template: what changed, how you tested it, screenshots for UI,
  and any security notes.
- A maintainer reviews every change. First-time contributors' CI runs start after a maintainer approves them.

By contributing you agree that your contribution is licensed under the MIT licence of the project, and you
agree to follow the [code of conduct](CODE_OF_CONDUCT.md).

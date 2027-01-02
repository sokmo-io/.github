## What changed

<!-- What this pull request does, and why. Link the issue or discussion. -->

## How I tested it

<!-- Tests added or run; for server changes, the Ubuntu release you tried it on. -->

- [ ] `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace`
- [ ] `npm run types:check`, `npm run check`, `node scripts/check-size.mjs`, `node scripts/check-docs.mjs` and `npx vp test run`
- [ ] A repair has a test that fails without it
- [ ] In another repository than the panel: every check in its `AGENTS.md`

## Documentation

<!-- Which pages did you change? WORKFLOW.md lists what belongs to which change. Write "none" when nobody would notice. -->

## Structure

<!-- Which part of the app decides what is new here, and is that the only place? A new component stays under 300 lines, a Rust function under 100. See "Code practice" in AGENTS.md. -->

## Screenshots

<!-- For UI changes: phone and desktop, light and dark. -->

## Security notes

<!-- Does this change what the panel or the agent can do on a server, what is stored, or who can see what? Say how it stays safe. Write "none" if it does not. -->

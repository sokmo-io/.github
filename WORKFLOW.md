# How a change gets into main

The way of one change, from the idea to `main`. It is the same in every Sokmo repository, for people and for coding
agents. [CONTRIBUTING.md](CONTRIBUTING.md) says how the code should be. This page says what to do, and in which order.

```
Look → Issue → Branch → Change → Prove → Review → Pull request → Merge → After
```

Do not skip a step because the change is small. A small change only makes the steps short.

## 1. Look

1. Read `AGENTS.md` of the repository, then the code around the change. For the panel and the agent, read
   `docs/architecture.md` and `docs/decisions/` too. A decision can already say no.
2. Look for an open issue or pull request about the same thing.
3. For a bug, find the cause in the code and prove it. Do not repair what you only suspect.
4. For a new screen or a large change, show a drawing or a short plan in the issue first. Wait for a yes.

**A security weakness stops here.** Never write it in an issue, a branch name or a pull request. Use the
[security policy](https://github.com/sokmo-io/sokmo/security/policy).

## 2. Issue

Every change has an issue, and a bug has one before its repair. Write what you checked in the code, not what you guess.

```markdown
## Current behaviour
What happens today, and where.

## Expected behaviour
What should happen instead, as the user sees it.

## Tasks
- [ ] One thing that can be finished and checked

## Tests
- [ ] What has to be proven, with the unusual cases
```

Give it a label for the kind (`bug`, `enhancement`, `documentation`), and an `area:` label and a milestone where the
repository has them.

Something else that you find on the way gets its own issue. It does not join this change.

## 3. Branch

```sh
git fetch origin
git switch -c short-name-of-the-change --no-track origin/main
```

Never commit to `main`. One branch has one topic. If a file you need is already over its limit, split it first, in a
pull request of its own that changes no behaviour.

## 4. Change

- Make the smallest change that solves the issue. Leave everything else as it is, its format and its words too.
- Use the part that is there before you write a new one.
- Ask what the change does to somebody who is not concerned: another site on the same server, an older agent, a
  second person at the same moment.
- Ask what happens when it stops in the middle, runs twice, or gets no answer.
- Write the test together with the change. Run it once **without** the repair and see it fail.
- Change the documentation in the same pull request, as the table below says.

### Documentation

| When this changes | Change this too |
|---|---|
| Something a user notices | An entry under `## [Unreleased]` in `CHANGELOG.md`, where there is one. Tests and moved code get none |
| How a part works | Its page in `docs/`, and `docs/architecture.md` |
| A choice that others have to follow | A new entry in `docs/decisions/`. Name it in the entry that it replaces |
| What can be installed, where it runs, or a limit | `README.md` |
| A connection to the outside, stored data, or who may do what | `docs/connections.md`, `docs/data.md` or `docs/trust.md`, and the policies on the website |
| A command or a check | `AGENTS.md`, and the contributing guide when it concerns every repository |
| A step that is finished, added or moved to another version | `docs/roadmap.md` |

Not every repository has all of these files.

Search the documentation for the old behaviour, its name and its version before you commit: one fact often stands in
several places. Check each sentence against the code, and remove what nobody needs. Everything in the repository is
public, so drafts, private notes and comparisons with other products stay out of it.

## 5. Prove

1. Run the tests of the part you changed while you work.
2. Before the push, run **every** check in `AGENTS.md` and read the exit code of each. A warning is a failure.
3. Look at a changed screen yourself, on a phone (390 px) and a desktop (1366 px), in dark and light, with one entry
   and with many.
4. Try a change of a server script or the agent on a test server with each Ubuntu version and web server it
   concerns. Say so in the pull request when you could not.
5. Never raise a limit, skip a test or loosen a check to get through.

A test that fails now and then is a bug. Give it an issue; do not only start it again.

## 6. Review

Somebody who did not write the change reads it before the merge. For a coding agent that is a fresh session, which gets
the issue and the two versions of the code, and not the opinion of the author.

Check each finding in the code. Repair what is true, and say why you leave the rest. Run the checks again after a
repair.

Only tests, only documentation, or code that was only moved: one careful reading of the whole change is enough.

## 7. Pull request

```sh
git add <files>
git commit -m 'Let one failure hold up nothing else'
git push -u origin short-name-of-the-change
gh pr create --base main --title '…' --body-file …
```

- The title is short and says what changes for the user.
- Fill in the template: what changed and why, how it was tested, pictures of a changed screen, notes on security, and
  what you left out on purpose.
- Write `Closes #12` only when every box of the issue is done. Otherwise write `Part of #12`.
- Write only what you did. A test that did not run is named as not run.
- Name no tool that helped to write the change, in no commit, branch, issue or comment. Whoever sends it answers for it.
- No password, key, real server address, customer data or private project, in the text and the pictures too.

## 8. Merge

A maintainer merges, or somebody a maintainer has allowed to. All of this has to be true:

- [ ] Every check is green, not only the required ones
- [ ] The review is done and its true findings are repaired
- [ ] The branch has no conflict with `main`

Use **Squash and merge**. Never force-push and never go around a check. When a check fails, read its log and find the
cause. Start it again only when the cause is outside the change.

Two open pull requests with a changelog entry get in each other's way, so merge one and update the other.

## 9. After the merge

1. Watch the run on `main` until it ends. A newer merge can cancel it; then watch that one. A red `main` comes before
   any other work.
2. Tick the boxes in the issue that are really done. Close it when none is left, and say what you left on purpose.
3. A release is a step of its own, and a maintainer decides about it. Before each candidate and each release, somebody
   reads the README, the roadmap, the trust page and the policies again, and repairs what is no longer true.

## When to stop and ask

- It costs money, or sends something to people outside the project.
- It deletes data, a server or somebody else's work, or cannot be undone.
- It turns off a protection, or needs a password, a key or a code.
- It is larger than the issue says, or the issue and the code do not agree.

Say what you found, what you propose and what you need, in a few plain sentences.

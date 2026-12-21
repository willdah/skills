# Configuring create-it

Each create-it phase skill reads a short markdown file for its phase. Run `/explore-it` to map your environment and draft them from what it finds, or write them by hand.

| Phase | Skill | File |
| --- | --- | --- |
| plan | `plan-it` | `plan.md` |
| build | `build-it` | `build.md` |
| stage | `stage-it` | `stage.md` |
| review | `review-it` | `review.md` |

## Where the files live

1. **Repo:** `docs/create-it/<phase>.md`, committed, shared by the team.
2. **User:** `~/.config/create-it/<phase>.md`, your own defaults for every repo.
3. **Built-in:** each skill's defaults, used for anything neither file sets.

Every file is optional. With none, the skills use their defaults and say so once.

## The headings

All are optional. Write them as plain markdown lists.

| Heading | Means | Repo and user both set it |
| --- | --- | --- |
| `## Rules` | Requirements the work must meet | Both apply |
| `## Gates` | Checks that must pass before the phase is done (commands preferred) | Both apply |
| `## Then` | The skill to chain into when this phase is done | Repo wins |
| `## Code Host` (in `stage.md` only) | Commands for your code host | Repo wins |
| `## Model` (in `build.md`, `stage.md`, `review.md`) | The model the phase runs on | User wins |
| `## Reviewers` (in `review.md` only) | Reviewers to turn off (`Off:`), specialists to add (`Specialist:`) | `Off:`: repo wins. `Specialist:`: both apply |

The methods (how to interview, build, write a PR, review) are built into the skills and cannot be swapped. To add a check of your own, write it as a Rules item, for example `- Also run the our-sox-check skill on changes under payments/`. review-it runs a skill named this way and reports its findings under Compliance.

A user file can add rules and gates, but never remove or weaken a repo rule or gate. To change a team rule, edit the repo file where the team can see it.

Text under any other heading is read as context, for example notes on your tracker.

### Code host and tracker

The **code host** is the platform that hosts your repo, pull requests and issues: GitHub, GitLab, Forgejo, Bitbucket. The skills use `gh` (GitHub) by default. For another code host, describe its commands in prose under `## Code Host` in `stage.md`: how to open a draft PR, mark it ready, post a review, and create an issue. Every skill that talks to the code host reads it, from the repo `stage.md` if it has one, else from the user `stage.md`. Where specs go is set in `plan.md` (default: an issue on the code host; with none, `docs/specs/<slug>.md`).

### Chaining and loops

`## Then` names the next skill, for example `- stage-it`. In `review.md`, `- build-it, up to 3 rounds` sets the fix loop. The default is 1 round. A loop also stops early when a review finds no `issue (blocking)` finding, or finds the same `issue (blocking)` findings as the last round. From round 1 on, review-it re-checks only the fix: the axes that blocked, plus correctness, read the earlier blocking findings and the diff since the last reviewed head. A problem in lines the fix did not change is at most a `suggestion (non-blocking)`. A force-push, a new spec version or no earlier review gives a full review again.

### Model

`## Model` names the model a phase runs on. Write one name, as your agent spells it, on the first non-empty line under the heading; a leading `- ` and backticks are stripped and the name is passed to your agent unchanged. Extra lines are ignored, with a note.

```markdown
## Model
- sonnet
```

- **The user file wins** over the repo file, because which models you can use depends on your agent and plan. With neither, the phase runs on your agent's default.
- **Plan has no `## Model`.** plan-it runs in your own session, on the model you chose there (`/model` in Claude Code).
- **Build and stage models apply only under `/create-it`**, which starts each phase in a new session on its model. A skill cannot change the model of the session it runs in, so `/build-it` and `/stage-it` run directly stay on your session's model and say so in their config line: `model sonnet (not applied: runs in your session)`.
- **Review model** applies to the reviewers review-it starts, whether you run `/review-it` or `/create-it`; under `/create-it` the review session runs on it too.
- **Fix rounds use the build model**, because a fix is build work. Set a different review model to reduce self-preference bias: a reviewer on the same model as the builder tends to favour its output.
- If your agent rejects the name, the phase runs on the agent's default and says so once.

### Reviewers

review-it starts one fresh, read-only reviewer per core axis, in parallel: `spec`, `correctness`, `maintainability`, `security` and `compliance`. All are on by default; compliance runs only when the repo documents compliance rules. To turn axes off, write them in `review.md`:

```markdown
## Reviewers
- Off: maintainability
```

If the repo `review.md` has `## Reviewers`, only its `Off:` applies, so a user cannot drop a reviewer the team keeps. Otherwise the user file's `Off:` applies, but it may turn off only `correctness`, `maintainability` and the built-in specialists, so a user cannot drop the team's security or compliance review. `spec` cannot be turned off in either file, because only the spec reviewer checks the acceptance criteria. review-it ignores a name it cannot turn off, or that is not a core axis or built-in specialist, and says so once. Each reviewer costs one subagent per review round, and `## Then` above sets how many rounds run.

Specialists review one area each and start only when their trigger matches the diff, so a change that matches no trigger costs nothing extra. Three are built in, each on by default:

| Specialist | Starts when the diff | Checks |
| --- | --- | --- |
| `docs` | changes behaviour, a CLI, flags or config that docs in the repo describe | the docs still match the change |
| `ux` | touches UI files: markup, styles, components, native screens | user flow, empty, loading and error states, accessibility |
| `architecture` | adds a module, public interface or dependency, or touches code an ADR covers | module boundaries, public interfaces, coupling, new dependencies, ADR conformance |

Turn one off like a core axis (`- Off: ux`). Add your own with a `Specialist:` line: a name, a trigger after `When`, then what to check or a skill to run. Lines from the repo and user files are added together. A line cannot use a core axis or built-in name, and a user line cannot reuse a name a repo line uses.

```markdown
## Reviewers
- Off: ux
- Specialist: migrations. When the diff adds or changes a database migration. Check that each migration has a rollback and does not lock a large table.
- Specialist: sox. When the diff touches `payments/`. Run the our-sox-check skill.
```

Specialist findings are tagged with the specialist's name, for example `suggestion (non-blocking, docs)`. The report lists the specialists that ran and those whose trigger did not match. A `## Rules` line that names a skill to run still works; its findings go under Compliance.

`/create-it` runs plan → build → stage → review in a fixed order and ignores every `## Then` line, except that it takes the round count N from `review.md`.

## What config cannot change

- No skill merges or approves a PR, and only review-it marks one ready.
- `review-it` never edits code.
- `build-it` gives new non-trivial logic and bug fixes a test that fails without the change, unless the spec's Out of scope says otherwise.
- `build-it` and `stage-it` do not hand off while a gate is red.

## Example: solo developer

`~/.config/create-it/build.md`

```markdown
## Rules
- Work in a git worktree next to the main clone, not a branch checkout.

## Then
- stage-it
```

`~/.config/create-it/stage.md`

```markdown
## Code Host
Forgejo at git.example.com. Use `tea` instead of `gh`:
- open a draft PR: `tea pulls create --head <branch> --base main -t "WIP: <title>" --description-file <file>`
- mark ready: edit the title to drop `WIP: `
- post a review: `tea api -X POST 'repos/{owner}/{repo}/pulls/N/reviews' -d @review.json`
- create an issue: `tea issues create -t <title> -d <body>`

## Then
- review-it
```

`~/.config/create-it/review.md`

```markdown
## Then
- build-it, up to 2 rounds
```

## Example: enterprise team

`docs/create-it/plan.md`

```markdown
## Rules
- Specs go to Jira project PAY with `jira issue create`; reference them as `PAY-123`.
- Every spec names a data-classification level.
```

`docs/create-it/build.md`

```markdown
## Rules
- Every DB migration ships with a rollback migration.
- No new dependency without an entry in DEPENDENCIES.md and a license check.
- Branches are named `<type>/PAY-<n>-<slug>`.

## Gates
- `make check`
- `make sast`
- `gitleaks detect --no-banner`
```

`docs/create-it/review.md`

```markdown
## Rules
- Also run the our-sox-check skill on changes under `payments/`.
- Changes under `payments/` need the SOX checklist in the PR body.
- A human marks PRs ready; review-it never does.
```

A developer's personal `~/.config/create-it/build.md` still applies on top: their rules and gates are added; the team's stay.

## Upgrading from 0.2

`## Use` and `## Forge` are no longer read. Delete `## Use` lines, or rewrite a team skill you want run as a Rules item. Rename `## Forge` to `## Code Host`. `configure-it` is replaced by `explore-it`.

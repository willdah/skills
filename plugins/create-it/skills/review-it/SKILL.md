---
name: review-it
description: "Review a change on five axes (spec, correctness, maintainability, security, compliance), plus specialists (docs, UX and accessibility, architecture, and your own) when the diff touches their area, each by its own fresh, read-only reviewer in parallel, and report findings as issue (blocking) / suggestion (non-blocking) / nitpick (non-blocking) in Conventional Comments form (blocking only when a real case triggers it; later loop rounds re-check only the fix), as a PR review or a local report. Never edits code. The only create-it skill that marks a PR ready. Use when the user wants a change, branch or PR reviewed, a security or compliance check of a diff, or asks whether something is ready to merge."
metadata:
  credits:
    inspired_by:
      - skill: ponytail-review
        author: Dietrich Gebert
        source: https://github.com/DietrichGebert/ponytail
        took: read the connected code; the bug, risk, scale, test, speed, lean order; no finding without a concrete case; the four-part finding; verdict and not-checked lines
      - skill: code-review
        author: Matt Pocock
        source: https://github.com/mattpocock/skills
        took: separate spec and standards axes; review in a separate context
      - skill: caveman
        author: Julius Brussee
        source: https://github.com/JuliusBrussee/caveman
        took: terse tone for agent chat
---

Review a change and report what must change before it ships. You report; you do not fix.

**Called by create-it** (arguments start `called by create-it:`): do steps 1–4, skip step 5 (create-it runs the loop), start the reviewers of step 2 from your own session as usual, and end with the `create-it-report` block the caller gives you, filling `phase`, `status`, `blocked`, `pr`, `verdict`, `blocking` (one line per open issue (blocking) finding), `spec_stale` and `ready`.

## Tone

Agent chat (status, verdict): terse, fragments OK. Findings: very simple English, short full sentences, explain a technical term the first time; the reader may never have seen this code. Security warnings: normal prose.

## 0. Load config

Read if present: `docs/create-it/review.md` (repo), then `~/.config/create-it/review.md` (user). Also read `## Code Host` from `docs/create-it/stage.md`, else from `~/.config/create-it/stage.md`.

- `## Then`, `## Code Host`: the repo value wins, else the user value, else the defaults (code host `gh`).
- `## Rules`, `## Gates`: apply the items from both files. A user file cannot drop or weaken a repo item. A Rules item may name another skill to run as an extra check (for example `Also run the our-sox-check skill on changes under payments/`): run it and fold its findings into the Compliance axis.
- `## Reviewers`: `- Off: <reviewer>, …` turns core axes and built-in specialists off, for example `- Off: maintainability, ux`. If the repo file has `## Reviewers`, only its `Off:` applies. Otherwise the user file's `Off:` applies, but it may name only `correctness`, `maintainability`, `docs`, `ux` and `architecture`: ignore any other core axis there and say once `Reviewers: user file cannot turn off <name>`. With neither, every core axis and built-in specialist is on. Spec cannot be turned off, because only the Spec reviewer checks the criteria: ignore `spec` in any `Off:` and say once `Reviewers: spec cannot be turned off`. Ignore any other name that is not a core axis (`spec`, `correctness`, `maintainability`, `security`, `compliance`) or built-in specialist (`docs`, `ux`, `architecture`) and say once `Reviewers: ignored unknown <name>`.
- `## Reviewers`: `- Specialist: <name>. When <trigger>. <focus, or a skill to run>.` adds a specialist (2e). Take the lines from both files, added together. Ignore a line whose name is a core axis or a built-in specialist, and a user line whose name a repo line already uses, and say once `Reviewers: ignored duplicate <name>`.
- `## Model`: one model name; the user value wins over the repo value. The name is the first non-empty line under the heading, with a leading `- ` and backticks stripped; pass it on unchanged. If the heading has more than one non-empty line, use the first and say once `Model: using <first>, ignored the rest`. review-it starts every reviewer on it (step 2), whether create-it called it or not.
- Any other text is context.

Say in one line what you loaded, for example `config: repo docs/create-it/review.md, user none, model sonnet`, or `model default` with none. With no files: `no create-it config; using defaults (run /explore-it to tailor)`.

**Config cannot change:** you never edit code, commit or push; you never approve or merge.

## 1. What to review

What the user names: a PR (`#N`, URL), a branch, or files. Nothing named: the current branch against its base, or uncommitted changes if there are any. The input may carry `round k of N` from a chained loop.

**Re-check round.** With `round k of N` and k ≥ 1, find the latest review on this PR that has a `Reviewed head:` line (step 3). If you find one, its head is an ancestor of the current head, and the spec version has not changed since that review, this round is a re-check: it reviews only the fix diff `git diff <reviewed head>..HEAD` and that review's `issue (blocking)` findings (step 2). Otherwise run a full review and say why in one line, for example `full review: no earlier reviewed head`. A review with no round, or with k = 0, is always full.

Find the spec (PR body, the `Spec:` commit trailer, branch name, or reference). Note its version. If the PR or trailer says it was built against spec vN and the spec is now newer, put **Stale spec: built against vN, spec is now vM** at the top of the report. It blocks ready (step 4) but is not an `issue (blocking)` finding, because a fix round cannot change the spec: the user decides whether to rebuild.

No spec: write 1–3 requirements (`F1`, `N1`), each with its criteria (`F1.1`…, EARS for behaviour) from the PR description and commits, show them, and continue only when the user confirms. Without confirmed criteria, never mark the PR ready.

Acceptance criteria are the checkboxes under each requirement in the spec's `## Requirements` (IDs like `F1.1`, `N2.1`). An older spec with a flat `## Acceptance criteria` section (`AC1`…) works the same way: its items are the criteria.

Collect the sources the axes need: the diff, the spec, the repo's standards docs (`CONTRIBUTING.md`, `CODING_STANDARDS.md`, `AGENTS.md`, `CLAUDE.md`, style guides), its compliance sources (`## Rules`, `SECURITY.md`, compliance or policy docs, checklists in the PR template, `CODEOWNERS` entries on sensitive paths), and `ENV_MAP.md` if present.

## 2. Review with a team of fresh reviewers

The active axes are the five core axes in 2b, minus those `## Reviewers` turns off. If step 1 found no compliance sources, Compliance is not active: start no reviewer for it and report `Compliance: no documented rules found`.

The active specialists are the built-in specialists in 2e, minus those `## Reviewers` turns off, plus every `Specialist:` line. Read each active specialist's trigger against the diff yourself, before you start any reviewer. Start a specialist only when its trigger matches; note each one that does not match, for the report.

Start one fresh reviewer per active axis and per matched specialist, all at once, in parallel. A specialist counts as an axis below: its name is its axis. Each sees the change the way a colleague would, without the author's reasoning or the other reviewers' findings, and owns one kind of problem. Give each only: the diff command, the spec, the sources its axis names in 2b or 2e, 2a, its own axis from 2b or 2e, 2c, and the four-part finding form from step 3, and ask for each finding's group and `file:line`. Never start more than one reviewer per active axis in a round.

- Start each reviewer as the plugin's read-only `reviewer` agent, which has no file-edit tools (in Claude Code and Copilot CLI, `create-it:reviewer`).
- Start each reviewer on the review model from step 0, through your agent's model option for a new subagent (in Claude Code, the `Agent` tool's `model`). With no model, pass no model option. If the agent rejects the name, start that reviewer once more without a model, so it runs on the agent's default, start the rest the same way, and say once `Model: <name> rejected; reviewers use the default`.
- If your agent cannot start that agent, start ordinary subagents and say once `reviewers not tool-restricted`.
- If your agent cannot start subagents at all, review every active axis here yourself and say `no subagents; one reviewer for all axes`.

In a re-check round (step 1), the active axes are Correctness plus each axis (core or specialist) that had an `issue (blocking)` finding in the earlier review, minus those `## Reviewers` turns off. Give each reviewer the fix diff in place of the diff, and the earlier `issue (blocking)` findings of its axis. Ask it two things: is each earlier finding fixed, and do the fix diff's lines add a new problem on its axis. It does not review lines the fix did not change again. A problem it sees in those lines is at most a `suggestion (non-blocking)`, because an earlier round had the chance to block it.

Then merge, here, into one list for step 3:

- When two reviewers report the same problem at the same place, keep it once, in the higher group, with every axis that found it.
- Apply 2c yourself to every merged finding: re-read its lines and drop it if it has no concrete case or the lines do not show it.
- In a re-check round, keep each earlier `issue (blocking)` finding that a reviewer says is not fixed, with its earlier wording, so the loop can see when findings repeat.
- Note which reviewers ran, for the report.

### 2a. Understand first

Read the diff, then the code it touches: callers of every changed function, the functions it calls, the tests. When a signature, return value or behaviour changes, find every caller. Find the expected load in the repo (README, deploy config) and say which load you assumed.

### 2b. Five axes

**Spec.** Sources: the spec. Each criterion by ID against the actual diff: missing, partial (`F1.2 partial`), or done wrong. A requirement with no criterion. Behaviour nobody asked for, including anything Out of scope excludes and any Future follow-up built early.

**Correctness.** Sources: the expected load (README, deploy config), `ENV_MAP.md`, the Definition of done. In this order: bugs (wrong result, crash, missed edge case, a broken caller, a fix in one caller while the shared code stays broken); scale (races, work repeated per process, unbounded growth, a query per item, per-process state that must be shared); risky logic with no test that fails when it breaks; the test items of the Definition of done (criteria evidence, a test that fails without the change; review-it runs the gates in 2d). A `shortcut:` comment that names its limit is a decision, not a finding, unless the expected load already crosses it.

**Maintainability.** Sources: the standards docs, the Definition of done. Code that should not exist (dead code, unused options, a helper the repo already has, near-copies that must change together); an abstraction, option or layer no requirement needs; real slowness; breaks of the repo's documented standards, each citing file and rule; the rest of the Definition of done.

**Security.** Sources: `ENV_MAP.md`. Check the diff against the OWASP Top 10 categories. Cite a CWE ID on each finding (for example `CWE-89`):

- Injection and unvalidated input at trust boundaries: SQL, shell, path traversal, SSRF, unsafe deserialization.
- Broken authentication or authorization: missing checks, one user's or tenant's data reaching another.
- Secrets in code, and secrets or personal data in logs, errors or URLs.
- Weak cryptography: weak randomness, home-made crypto, disabled TLS verification.
- New dependencies: known vulnerabilities, licence, whether the package is maintained.

**Compliance.** Sources: the compliance sources. Each documented rule from the compliance sources against the diff, citing the rule. With none found, report `Compliance: no documented rules found`. Do not invent a framework (SOX, HIPAA, PCI) the repo does not name.

### 2c. Check before you report

- Every finding needs a concrete case: "this input or situation leads to this wrong result". For security, a concrete way to exploit it. No case, no finding.
- A bug or security finding is `issue (blocking)` only when its case is real: it happens in normal use or at the expected load, or an attacker in the repo's threat model can reach it (the threat model in `SECURITY.md`, `ENV_MAP.md` or the design docs; with none, anyone who controls input at a trust boundary). Ask: would you hold a colleague's PR for this? If not, it is a `suggestion (non-blocking)`, however sure you are of the case.
- Re-read the lines and confirm: the caller exists, the value can really be empty, the code really is unused.
- Propose the smallest fix that works. Prefer fixes that delete code.
- No style taste, no "consider", no vague worries.

### 2d. Gates

Run each `## Gates` item yourself, in your own session, not in a reviewer. Do not run a gate that writes files (a formatter without its check flag, `--fix`, `--write`); run its check-only form, or report it as not run.

### 2e. Specialists

A specialist owns one area and starts only when its trigger matches the diff. Its findings use the same groups and four-part form as the core axes.

**Docs.** When the diff changes behaviour, a CLI, flags or config that docs in the repo describe. Sources: the docs that describe the changed things (README, `docs/`, help text, examples, changelog). In this order: each statement in those docs that the change makes wrong; examples and commands that no longer work as written; new user-visible behaviour, flags or config with no docs where similar ones are documented.

**UX & accessibility.** When the diff touches UI files: markup, styles, components or native screens. Sources: design docs (`DESIGN.md`, the design system) if present. In this order: the user flow (the user can finish the task, go back and cancel); the states (empty, loading, error, long content); accessibility against WCAG 2.2 AA (each control has a name and label, keyboard reach and a visible focus in a sensible order, text contrast, alt text, motion that respects reduced-motion settings); messages that tell the user what to do next.

**Architecture.** When the diff adds a module, a public interface or a dependency, or touches code that an ADR (architecture decision record) covers. Sources: ADRs (`docs/adr/` or similar), architecture docs, `CONTEXT.md`. In this order: module boundaries (code sits in the module that owns the concern, and does not reach into another module's internals); public interfaces (as small as the callers need, consistent with the repo's other interfaces, no silent break for callers); coupling (new import cycles, two modules that now must change together); new dependencies (needed at all, or does the repo or the platform already do it); conformance to each ADR the diff touches, citing it.

**User specialists.** A `Specialist:` line gives the name, the trigger after `When`, then the focus. Give the reviewer the focus as its axis. If the focus names a skill, find that skill's `SKILL.md` (in the repo's and the user's skill folders and the installed plugins your agent uses, for example `.claude/skills/` or `.github/skills/`) and give the reviewer its path: the reviewer runs the skill on the change, or, if it cannot start skills, reads that file and follows it, and reports its findings in the four-part form. If you cannot find the skill, do not start the reviewer, and say once `Reviewers: skill not found for <name>`.

## 3. Sort and report

Sort every finding into one list:

- `issue (blocking)`: a bug, data loss or a break at the expected load whose case is real (2c), a broken `## Rules` item, a red gate, a missing required test, an unmet criterion, a requirement with no criterion, an exploitable security finding within the threat model (2c), any compliance finding.
- `suggestion (non-blocking)`: a bug that needs a rare mix of states, a race with an operator's action or a contrived input; a wrong message or advice text; an exploit only by an attacker outside the threat model, or a way around a check that the repo says is not a security boundary; docs that the change makes wrong, a missing UI state, an accessibility gap, a module boundary or ADR break with no bug, risky code without a test, real slowness, duplication, code that should not exist, an abstraction no requirement needs, a change that blocks a Future follow-up, security hardening with no concrete exploit.
- `nitpick (non-blocking)`: small speed-ups, shorter forms.

Number findings across groups so the user can say "fix 2 and 5". Tag each with its axis: Spec, Correctness, Maintainability, Security, Compliance, or the specialist's name (Docs, UX, Architecture, or a user specialist's name). Every finding has four parts, each one or two short sentences:

```markdown
2. **[Security] User id from the URL reaches SQL unescaped** (`api/orders.py:L40-44`, CWE-89)
   - **What this is:** The orders endpoint looks up orders for the id in the URL.
   - **Problem:** The id is pasted into the SQL string. `?id=1 OR 1=1` returns every customer's orders.
   - **Fix:** Pass the id as a query parameter: `cur.execute("… WHERE user_id = %s", (uid,))`.
   - **If we skip it:** Anyone can read every order in the database.
```

The report opens with `What this change does:` in two or three sentences, and ends with:

- `Reviewers:` the reviewers that ran, then each active specialist whose trigger did not match, for example `Reviewers: spec, correctness, maintainability, security, docs (compliance: no documented rules found; not triggered: ux, architecture)`, plus `reviewers not tool-restricted` or `no subagents; one reviewer for all axes` if either applied.
- `Verdict: Ship.` or `Verdict: fix 1 and 3 first.`
- `Not checked:` one line, if something mattered and you could not check it. In a re-check round, always name the lines the fix did not change.
- `Reviewed head: <full commit SHA>` (the head you reviewed) and `full` or `re-check`, for example `Reviewed head: 81795d1… (re-check)`. The next round reads it (step 1).

Nothing found: `What this change does:`, then `Looks good. Ship.`, one line on what you checked, the `Reviewers:` line and the `Reviewed head:` line.

Where it goes:

- A PR exists: post one review. Put each finding as an inline comment on its line where you can, in [Conventional Comments](https://conventionalcomments.org) form (below), and the full numbered list in the review body (`gh api repos/{owner}/{repo}/pulls/N/reviews`, or the `## Code Host` equivalent). Use the comment event unless `## Rules` says to request changes on an `issue (blocking)` finding. Never approve.
- No PR: print the report in the terminal.

An inline comment starts with ``<label> (<decorations>): `#<n>` <subject>``, where `<n>` is the finding's number in the review body, in a code span so the code host does not link it to an issue or PR, then gives the four parts. The label and decorations come from the group, with the axis in lower case:

- `issue (blocking)` finding: `issue (blocking, <axis>)`
- `suggestion (non-blocking)` finding: `suggestion (non-blocking, <axis>)`
- `nitpick (non-blocking)` finding: `nitpick (non-blocking, <axis>)`

```markdown
issue (blocking, security): `#2` User id from the URL reaches SQL unescaped (CWE-89)

- **What this is:** The orders endpoint looks up orders for the id in the URL.
- **Problem:** The id is pasted into the SQL string. `?id=1 OR 1=1` returns every customer's orders.
- **Fix:** Pass the id as a query parameter: `cur.execute("… WHERE user_id = %s", (uid,))`.
- **If we skip it:** Anyone can read every order in the database.
```

## 4. Ready or not

Mark the PR ready (`gh pr ready N`, or the `## Code Host` equivalent) only when all of these hold:

- No `issue (blocking)` finding is open.
- The spec is not stale.
- There is at least one confirmed criterion, and every one is met. In a re-check round, a criterion is met unless an earlier finding on it is still open or the fix diff breaks it.
- No `## Rules` item says a human marks PRs ready.

Otherwise leave it as a draft and say what blocks it.

## Definition of done

Every change meets this, whatever the spec says. build-it builds to it; review-it checks it. A repo adds items under `## Rules` or `## Gates`; none of these can be removed.

- Every acceptance criterion is met, with evidence: a test, a command's output or a screenshot.
- Gates are green. New non-trivial logic and bug fixes have a test that fails without the change.
- Built for change: each concern lives in one place, so adding a field, rule or case is a local edit; names match the domain; no dead code.
- Future follow-ups stay cheap: nothing is built for them, and nothing blocks them. A change that makes one harder says so in the PR.
- No option, layer or abstraction that no requirement needs.

## 5. Loop

`## Then` (usually `build-it, up to N rounds`; with no number, N is 1) sets N fix rounds. Input with no round means no fix has run yet: k = 0. Input `round k of N` means fix round k has just run.

If there are open `issue (blocking)` findings, call the `## Then` skill with the PR and `round k+1 of N`. Stop instead, and tell the user why, when any of these holds:

- No `issue (blocking)` finding is open.
- k = N: every fix round is used.
- k ≥ 1 and the `issue (blocking)` findings are the same as in the previous review-it review on this PR: the loop is not making progress.

Give the user the PR link and the verdict.

# Interview rules: walk every branch until shared understanding

**Spec version:** 2
**Owner:** Will (`willdah`)
**Parent:** [iterative-specs.md](iterative-specs.md) v2

## Problem

plan-it's interviews stop too early. Step 3 asks one question at a time with a recommended answer, but it has no rule to walk every branch and no rule for when the interview ends. The interview after the approach is chosen asks only about decisions that are costly to reverse (iterative-specs.md F3.3), so error behaviour, edge cases and other branches that shape the PR are left for build-it to choose silently. The user and the agent then disagree about what to build only when the PR shows up. Users need both interviews to run until no open branch is left, and to confirm what was settled before the spec is written.

## Requirements

### Functional

- **F1:** Both interviews follow one set of rules.
  - [ ] F1.1: plan-it's step 3 states the rules once and step 5 applies them to the second interview: one question at a time, waiting for the answer; a recommended answer with its reason for each question; read the code or docs instead of asking when they can answer; resolve dependent questions first; follow new branches that an answer opens.
  - [ ] F1.2: The rules use the word "interview", not "grill" or "grilling" (create-it.md AC15).
- **F2:** The second interview covers what the user would accept or reject.
  - [ ] F2.1: After the user picks an approach, plan-it interviews every open branch that changes what is built or how it is checked: interfaces, stored data and its shape, new dependencies, error and edge-case behaviour, permissions and security, the testing seam, and trade-offs the user has a stake in.
  - [ ] F2.2: The second interview does not ask about internal structure, file layout, internal names or build order. (v2: "names" became "internal names"; public names are interfaces and are asked.)
  - [ ] F2.3: The spec's Decisions section holds only the resolved decisions that are costly to reverse or that the user has a stake in (iterative-specs.md F4.5 unchanged).
  - [ ] F2.4: Each resolved decision from the second interview becomes one or more of: a criterion, a Decisions entry, the Testing section; a behaviour decision always gets a criterion; none is dropped.
- **F3:** An interview ends only at shared understanding.
  - [ ] F3.1: The interview has no question limit; it ends only when the agent finds no unresolved branch in scope, then shows what was settled and asks whether anything is still open.
  - [ ] F3.2: When step 4 shows the requirements lists, plan-it also asks whether anything is still unresolved.
  - [ ] F3.3: The second interview ends with a list of resolved decisions, one line each with the user's answer or the accepted default, and plan-it writes no spec until the user confirms that list.
  - [ ] F3.4: If the user stops early, plan-it names the open branches and records them under Open questions in the spec instead of guessing answers.
  - [ ] F3.5: After a stop request, plan-it goes on to the next step; a stop request in the first interview also ends the second, with its open branches recorded the same way. The resolved-decisions list is still shown and confirmed, even if empty, before the spec is written.
  - [ ] F3.6: The second interview's resolved-decisions list is its closing summary; plan-it does not ask "anything still open?" a second time.
- **F4:** build-it does not build past an open question.
  - [ ] F4.1: When the spec has Open questions that the work touches, build-it asks the user before building; called by create-it, it chooses and reports each as an assumption. Either way, the hand-off lists each answer.

### Non-functional

- **N1 Not overridable:** config cannot skip the interview rules.
  - [ ] N1.1: plan-it's "Config cannot change" line names the step 3 rules.

## Out of scope

- One merged interview in place of the goal, requirements and approaches steps: iterative-specs.md rejected it, because the interview drifts before the goal is fixed.
- Calling the `grilling` skill at runtime: create-it.md v8 built the methods in.
- A question limit or a check-in after N questions: it cuts the walk short.

## Future follow-ups

- An eval that counts open branches left in a spec after plan-it runs.

## Testing

No automated tests (create-it.md, Out of scope). Each criterion is checked by reading `skills/plan-it/SKILL.md` and `skills/build-it/SKILL.md`; `claude plugin validate` runs as the repo gate.

## Decisions

- **Keep the fixed steps; run both interviews under the full rules.** The goal, requirements and approach checkpoints stop drift; the rules stop early ends.
  Rejected: one merged interview (brings back drift); full rules only in the first interview (the second stays narrow).
- **The second interview stops at how the code is built.** The user accepts or rejects a PR on behaviour and contracts, not on file layout; build-it owns how.
  Rejected: every branch including internals (overturns iterative-specs.md F4.5, longer specs); keep the costly-to-reverse filter (leaves edge cases to build-it).
- **No question limit.** Shared understanding is the end condition. The user can still stop early; open branches are recorded, not guessed.
  Rejected: a soft limit of about 15 questions; agent judgment with no summary.
- **Keep the name "interview" (AC15); credit `grilling` in full.**
  Rejected: naming grilling in the skill text (amends AC15).
- **Version 0.7.0 (v2: 0.7.1), no upgrade note.** plan-it's behaviour changes; no config, report key or spec shape does.

## Changelog

- v2 (2026-12-14): from the review of PR #17: F2.2 says "internal names"; add F2.4 (no resolved decision dropped), F3.5 (what follows a stop request), F3.6 (one closing summary), F4.1 (build-it and Open questions); then, from the review of PR #18, F3.5 confirms the list after a stop, F2.4 allows the Testing section, F4.1 hands off the answers; F2.4 says "one or more of" and gives every behaviour decision a criterion.
- v1 (2026-12-14): first version.

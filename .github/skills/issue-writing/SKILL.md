---
name: issue-writing
description: Rules and templates for writing a new issue in an issue tracker - a bug (problem with severity, steps to reproduce including the behaviour of external systems, expected behaviour per step, cause, task) or a feature (goal, current state, requirements, acceptance criteria, task). Use when creating an issue or a sub-issue, or when drafting an issue text for the user.
metadata:
  author: vsirotin
  version: "1.0"
---

# Writing issues

This skill covers **new** issues. An issue that exists is changed only as
[common-development](../common-development/SKILL.md) §1.4 allows (comments, ticked boxes, a replacing issue). Issues
that span several projects are split and linked as the [bug-fixing](../bug-fixing/SKILL.md) skill describes in "Bugs
across several projects"; each of them is written with this skill.

## 1. Types and templates

| Type | Template | Use for |
|------|----------|---------|
| Bug | [templates/bug.md](templates/bug.md) | Behaviour that differs from the specification or from what a user can reasonably expect. |
| Feature | [templates/feature.md](templates/feature.md) | New behaviour, or a change of behaviour that works as specified today. |

Choose the type by the question "is the current behaviour wrong?" (bug) or "is it missing or to be changed?"
(feature). For other kinds of work (an experiment, a clean-up) there is no template yet: use the feature template
and drop the sections that do not fit.

The templates contain guidance in HTML comments (`<!-- ... -->`). Remove them from the final text. Keep the headings
and their order; an optional section (marked so in the template) is dropped when it would be empty, a mandatory one
stays and says what is unknown (for example "Cause: not yet found"). The sections that remain are numbered without
gaps.

## 2. General rules

1. **Written for a stranger.** The reader is a developer or an agent who was not part of the conversation in which
   the issue arose. Every term is either common in the project or explained once. No "as discussed", no references to
   a chat.
2. **Title = symptom or outcome.** A bug's title names what the user or the system observes, a feature's title names
   the result. Neither names the fix. Short (at most about 80 characters); a known identifier (for example the id of
   a known deviation in a test project) goes in parentheses at the end.
3. **One issue, one problem.** Two independent problems are two issues, even when they were found together; they
   reference each other.
4. **Observation apart from explanation.** What was observed (steps, evidence) is kept apart from what is concluded
   (cause, proposal). A conclusion is marked as **confirmed** (by a test, a log or the code) or **assumed**.
5. **Versions.** Every statement about behaviour names the version of each participating system in which it holds.
6. **Code locations** are a path from the repository root and the class and function (`src/x/y.ts`,
   `Foo.bar`); no line numbers, they drift.
7. **Evidence is minimal and clean.** Quote only the lines of a log that carry the point. Mask secrets, tokens, codes
   of payment or access and personal data (keep only a few characters, for example `PR*vS`).
8. **Tasks are a checklist** (`- [ ] ...`) that can be ticked one by one; the last items cover the partner projects
   and the documentation, where they apply.

Practical hints: check the login and the labels of the repository before creating an issue (use its label for bugs
or features if it has one); write the text to a temporary file and pass the file (`gh issue create --body-file ...`),
which avoids shell quoting problems with backticks and `$`. Give the user the link of the created issue.

## 3. Bug

Sections (see [templates/bug.md](templates/bug.md)):

1. **Problem**: a short description (two or three sentences) and the **severity** with its consequences:
   - **critical**: loss of money or data, a security issue, or the main function unusable; no workaround;
   - **major**: a function fails or gives wrong results for a group of users or in a common situation, or the user
     is misled without noticing;
   - **minor**: cosmetic, rare, or with an easy workaround.

   The explanation says who is affected, how often or under which conditions, and what it costs. A rare bug with a
   high cost is still critical.
2. **How to reproduce**: first the **preconditions** (versions of all participating systems, configuration, data,
   environment such as the network); then **numbered steps**. Each step is one action of the user or one event of a
   participating system, and says who acts (user, client, server, an external service). The behaviour of an external
   system is a step of its own, also when it is the trigger. The observed result is written at the step where it
   appears. A bug that cannot be reproduced at will says so and how it was seen (then **Evidence** carries it).
3. **Evidence** (optional): logs, ids and data of a concrete case. It supports the steps and does not replace them.
4. **Expected behaviour**: for each step whose result is wrong, "On step N: ...", with the source of the expectation
   (a section of a specification, a test concept). Questions that the fix has to decide are listed separately as
   **open decisions**, with the options.
5. **Cause**: the version in which it was analysed and whether it is confirmed or assumed, then the chain from the
   trigger to the wrong result through the code. "Not yet found" is a valid content.
6. **Task**: the checklist. It starts with a failing test that reproduces the bug (bug-fixing workflow), ends with the
   checks and, where it applies, with the candidate for the integration tests of a partner test project (bug-fixing
   step 6: where, or why not). **Acceptance**: the observable result that ends the work.

## 4. Feature

Sections (see [templates/feature.md](templates/feature.md)):

1. **Goal**: who needs what and why, in a few sentences. The benefit, not the solution.
2. **Current state**: what exists today (with the version), what is missing or hinders.
3. **Requirements**: numbered, each one testable on its own. **Out of scope** lists what the reader might expect but
   is not part of the issue.
4. **Design notes** (optional): the parts and interfaces concerned, partner projects, decisions already made (with
   who made them), **open decisions** with the options.
5. **Acceptance criteria**: observable results, one per requirement or group of requirements; "given ..., when ...,
   then ..." where a sequence matters.
6. **Task**: the checklist in the order of the feature-development workflow (interfaces, tests, implementation,
   checks), then documentation and the issues of partner projects.

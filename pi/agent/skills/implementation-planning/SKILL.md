---
name: implementation-planning
description: Creates repository-informed implementation plans divided into independently reviewable PRs and commit-sized changes. Use when asked to plan a feature, refactor, migration, bug fix, or multi-phase engineering effort. Always saves the plan in the project under .agents/plans/ using a short, unique, descriptive filename.
---

# Implementation Planning

Create actionable plans grounded in the current repository rather than generic recommendations. Do not implement the planned work unless the user separately asks for implementation.

## Required output

Always save the completed plan as:

```text
.agents/plans/<plan-name>.md
```

Choose `<plan-name>` as follows:

- Use a short, specific, lowercase kebab-case description of the implementation.
- Prefer two to five meaningful words, such as `worktree-creation` or `oauth-token-refresh`.
- Inspect `.agents/plans/` before choosing the name.
- Do not overwrite an existing plan unless the user explicitly asks to update it.
- If the obvious name exists, add a meaningful scope qualifier rather than a timestamp or an arbitrary number.

Create `.agents/plans/` if it does not exist. In the response to the user, link or clearly name the saved path and briefly summarize the plan.

## Planning workflow

### 1. Establish repository state

Before planning:

1. Read the repository's agent instructions and relevant documentation.
2. Inspect `git status` and preserve all existing user changes.
3. Explore the relevant source, tests, configuration, build commands, and recent conventions.
4. Verify current behavior where practical; do not infer APIs or capabilities solely from names or help text.
5. Identify constraints such as compatibility guarantees, security boundaries, platform support, and required checks.

Do not edit application code while producing the plan.

### 2. Clarify scope and decisions

Translate the request into:

- Objective and user-visible outcome.
- Explicit in-scope and out-of-scope behavior.
- Current repository state relevant to the work.
- Proposed UX, API, data model, or operational conventions.
- Assumptions and decisions supported by repository evidence.
- Material ambiguities that require user input.

Ask the user before finalizing when an ambiguity materially changes behavior or architecture. If progress is still useful, save a clearly marked draft plan containing the unresolved decision.

Avoid speculative frameworks. Prefer the smallest complete vertical slices that fit the project's existing architecture.

### 3. Divide work into reviewable delivery units

Organize the implementation into PRs, then commits within each PR.

Each PR should:

- Deliver a coherent, independently reviewable outcome.
- Preserve a working repository at its boundary.
- State its user-visible behavior and acceptance criteria.
- Avoid depending on unrelated cleanup.
- Include tests and documentation needed for its behavior.

Each commit should:

- Represent one small, coherent change.
- Explain the specific code, tests, and documentation affected.
- Be ordered so later commits build cleanly on earlier ones.
- Avoid mixing mechanical refactors with behavioral changes unless inseparable.
- Be appropriately sized; do not invent multiple commits for a trivially small task.

Respect any repository-specific review workflow. If the project requires stopping after each uncommitted commit-sized change, make that explicit in the delivery plan.

### 4. Make the plan implementation-ready

For every PR or commit, include enough detail to guide implementation without prescribing unsupported internals:

- Behavior being added or changed.
- Likely components or file areas involved, based on inspected code.
- Error handling and failure-state expectations.
- Test strategy, including important success and edge cases.
- Documentation or migration updates.
- Dependency, compatibility, security, and portability considerations.
- Validation commands required by the repository.

For workflows with multiple side effects, define operation ordering, preflight checks, partial-failure behavior, cleanup policy, and what is retained for recovery.

### 5. Review and save

Before saving, verify that the plan:

- Matches the request and current repository.
- Distinguishes verified facts from recommendations.
- Does not advertise unimplemented behavior as current behavior.
- Covers testing, documentation, errors, and important edge cases.
- Calls out assumptions, trade-offs, risks, and unresolved questions.
- Uses PR and commit boundaries that can actually be reviewed independently.
- Includes a final validation and definition-of-done section.

Then write the plan to its required project path and inspect the saved file for formatting and completeness.

## Recommended plan structure

Adapt this structure to the task; omit sections that genuinely do not apply.

```markdown
# <Feature or change> implementation plan

## Objective

## Scope

### In scope

### Out of scope

## Current state

## Proposed behavior and decisions

## Delivery plan

### PR 1: <independently useful outcome>

**Outcome:** <observable result>

#### Commit 1: <coherent change>
- Implementation
- Tests
- Documentation

#### Commit 2: <coherent change>
- Implementation
- Tests
- Documentation

**Acceptance criteria:**
- ...

### PR 2: <next independently useful outcome>

## Testing and validation

## Risks and mitigations

## Assumptions and open questions

## Definition of done
```

Use concrete examples where they clarify CLI syntax, configuration, API contracts, schemas, or lifecycle ordering. Keep the plan concise enough to review while preserving the decisions needed to implement it safely.

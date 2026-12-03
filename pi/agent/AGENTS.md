# General engineering guidance

These instructions apply across projects. Follow project-specific instructions as well.

## System design and code

- Name long-lived contracts by what they do, not by their age or current role. Names such as "legacy" and "new" become misleading as the system evolves.
- Use one authoritative mechanism to dispatch supported variants. Validate against it rather than maintaining a separate list, and test that every declared variant has an implementation.

## Technical reasoning

- Distinguish established facts, hypotheses, expectations, and measured results. Do not describe a known constraint as merely a risk or an expected benefit as proven.
- Explain the actual causal mechanism behind a limitation. Do not confuse an unavailable input with an available input that has different provenance or characteristics.

## PR descriptions and documentation

- Lead PR descriptions with why the change is worthwhile and being made, before listing implementation details.
- State caveats as qualifications to the expected benefit. Make clear what remains unproven without obscuring the rationale.
- Make PR descriptions stand alone; avoid references that require a separate plan to interpret.
- Identify preparatory changes explicitly: what they enable, what remains for a follow-up, and what they do not yet change in production.
- Describe software changes with literal, precise verbs. Avoid metaphors such as "teach" when no learning occurs.
- Omit routine CI-validation boilerplate; include validation details only when they convey something distinctive.

## Editing and verification

- After changing a remote artefact such as a PR description, read it back and inspect the resulting content, not just the command's exit status.

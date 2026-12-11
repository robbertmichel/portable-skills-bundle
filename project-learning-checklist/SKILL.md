---
name: project-learning-checklist
description: Maintain a concise project-specific checklist from verified recurring implementation and review errors, including text-size boundaries, identifier semantics and contract consistency.
---

# Project learning checklist

Use an existing project checklist if present. Add a narrow item after a verified recurring error or an explicit owner requirement. Record the observed failure, applicable scope, preventative check and evidence/test reference. Merge duplicates and retire superseded items; do not load an ever-growing history into every prompt.

Before presenting an implementation, check applicable items:
- Reuse: inspect existing helpers before introducing another implementation.
- Real interfaces: confirm imports, signatures, dependencies and versions against the actual project. Resolve paths from a declared base; do not confuse process cwd, repository root and package root.
- Edits: remove obsolete code where safe; avoid stacking workarounds. Preserve unrelated correct code. Consistently update names across callers, tests and documentation when renaming. Maintain a small terminology table if ambiguity recurs.
- Types and rows: enforce the declared input contract, including boundary values and malformed rows. For data-only rows, functions/callables with matching attributes are not automatically valid records. Do not universalize a language-specific test convention.
- IDs: distinguish unique entity keys from repeated foreign-key references. If duplicates are ambiguous, ask whether they represent references, replacement/update semantics or intentional invalid input. Do not silently deduplicate invalid entity definitions.
- Text size: keep characters, UTF-8 bytes, tokenizer tokens and context capacity distinct. Measure with the implementation language's actual semantics; test ASCII, accented text, emoji, combining sequences and the exact boundary where relevant. JavaScript UTF-16 length is not automatically a Unicode code-point count. Specify code points versus grapheme clusters when user-visible length matters. Never transfer chat limits to code/file envelopes without a requirement.
- Validation/security: validate at trust boundaries using declared types/schema. Use the project's approved secret adapters; do not hardcode secrets or force an unapproved migration to environment variables.
- Tests: exercise actual logic, non-mutation/copying where required, idempotence when specified and meaningful error paths. Keep tests independent enough to catch the original failure. Rerun prior regressions after a focused correction.
- Evidence: distinguish proposed, applied, tested, reviewed and delivered. No invented commands, results, logs or independent-review claims.

For new language/toolchain work, inspect project conventions and authoritative documentation for suitable helpers before inventing utilities or adding dependencies. Record provenance and version applicability. Online research and installation still require the host's applicable authorization.

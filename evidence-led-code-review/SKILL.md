---
name: evidence-led-code-review
description: Review local-model designs, implementations and failed attempts against explicit acceptance criteria, providing actionable expected-versus-actual feedback without expanding scope.
---

# Evidence-led code review

Review the exact supplied revision and declared stage. Design review evaluates whether the plan covers the criteria; it cannot require completed implementation or passing tests before coding begins.

For every blocking finding provide:
1. The original criterion or supported security/correctness requirement.
2. The exact source/design evidence and a reproducible counterexample when available.
3. Expected versus actual behavior, with the observed failure kept separate from hypotheses.
4. The smallest suggested correction and a runnable check the developer can use before resubmission.

Recheck your own finding against actual helpers, types, fixtures and declared environment. Withdraw unsupported objections explicitly. Do not reject an intentional stub as a defect in the plan to replace it, demand optional tooling, or treat formatting preferences as acceptance requirements.

After a failed model attempt, ask that model to explain its actual output using the exact failure evidence before another correction, when within the approved allowance. Preserve the explanation as a hypothesis; it does not override tests. Avoid asking it to regenerate everything. Current unknowns may be investigated through existing logs or controlled cases; missing historical evidence must remain unknown.

Tests should have descriptive behavior names and clear arrange-act-assert structure. Cover applicable happy paths, boundaries and failure states without over-mocking. Keep protected tests unchanged during a repair unless a separately reviewed test defect is established. Review a proposed test's oracle, not merely its execution result. Apply available SAST to supported languages, recording coverage gaps rather than claiming universal security.

Use a compact report: criterion, evidence, expected/actual, correction, check, verdict. Public explanations must be useful; do not demand private chain-of-thought. A single model in separate roles is self-review. Never claim an independent reviewer, execution, test pass or repository inspection that did not occur.

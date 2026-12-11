---
name: bounded-local-development
description: Develop a local project autonomously within an approved scope, using small designs, incremental repairs, executed checks and resumable checkpoints.
---

# Bounded local development

Use for an approved implementation package, including work delegated to one local Gemma model.

- Inspect existing code, helpers, project instructions, toolchain and tests first. Describe the deliverable, numbered acceptance criteria, exclusions and verification before implementation. Missing optional features are not blockers.
- For a new project, agree a high-level design before detailed package designs. Keep each package independently designable, buildable and testable. Establish the data schema separately from workflows consuming it when that reduces uncertainty.
- Continue ordinary implementation, checks and bounded corrections within existing authorization. Skills do not authorize credentials, installations, service starts, network access, permission changes, publishing or destructive actions. Apply the host project's boundaries; do not invent repeated permission gates for already authorized work.
- Before changing an accepted design, identify the exact affected criterion. Discuss an optional addition separately; seek owner approval if it changes scope. A reviewer cannot silently add requirements.
- Preserve correct code and existing interfaces. Prefer the smallest exact edit over a rewrite; inspect the full affected function and its callers. Use complete replacement only when necessary and fully inspected.
- Before review, run available acceptance checks and preserve failures. If a model supplies code without tools, label it a proposal until the host actually applies and tests it.
- Set a correction limit proportional to the package and agreed with the owner. Never reset spent limits or retry an uncertain external write. At exhaustion, report the smallest remaining defect and evidence; host takeover is distinct authorship, not model success.
- When a material owner decision is needed, ask concise numbered questions and save the pending state. Waiting has no arbitrary expiry; resume on an explicit answer/action.
- Keep a project-local checkpoint: approved scope/revision, actual edited files, executed checks/results, failures, open questions, next action and required permissions. Update it after each package and before interruption. Do not copy secrets or historical guesses into it.

For role-separated work on one model, use development and review passes with different prompts. This remains self-review, not independent review. Executed tests, source inspection and host validation decide acceptance.

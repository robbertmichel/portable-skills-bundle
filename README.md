# Portable local AI skills

A small, portable bundle of practical instructions for developing and reviewing local projects with an AI assistant. It is written from verified Gemma development lessons, but the skills are model-neutral and contain no executable automation, model weights, credentials or runtime configuration.

Use the bundle with Codex, Gemma, or another compatible local-agent host. The Markdown files describe what to inspect, when to stop, how to verify results, and how to preserve the host project's permissions and boundaries.

## What's inside

| Skill | Purpose |
| --- | --- |
| [Bounded local development](bounded-local-development/SKILL.md) | Implement approved work in small, verifiable steps while keeping project scope and permissions explicit. |
| [Evidence-led code review](evidence-led-code-review/SKILL.md) | Review changes for behavior and correctness using evidence, tests and source inspection rather than assumptions. |
| [Local runtime efficiency](local-runtime-efficiency/SKILL.md) | Measure, diagnose and improve local runtime behavior without inventing guaranteed cache or performance gains. |
| [Preserve sensory meaning](preserve-sensory-meaning/SKILL.md) | Keep sound, physical appearance, feelings and inference distinct during translation. |
| [Project learning checklist](project-learning-checklist/SKILL.md) | Capture recurring project defects and turn useful lessons into durable, low-noise improvements. |
| [Verify source repetition](verify-source-repetition/SKILL.md) | Check repeated model output against the current source turn before preserving or retrying it. |

The translation skill includes a [24-language paired benchmark](preserve-sensory-meaning/references/eu-translation-sense-benchmark.md) for contrasting sound and appearance meanings.

## Install

Copy or extract the skill folders into the destination Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R bounded-local-development evidence-led-code-review local-runtime-efficiency \
  preserve-sensory-meaning project-learning-checklist verify-source-repetition \
  ~/.codex/skills/
```

From the parent directory, this can also be packaged as a regular ZIP:

```bash
zip -r portable-skills-bundle.zip portable-skills-bundle
```

Inspect existing destination folders before copying. Do not overwrite local adaptations. Keep each folder's `SKILL.md` and reference files together, then start a new session so the host can discover the skills.

These files do not install themselves and are not automatically loaded by a host that uses different skill or prompt mechanisms. The host should select only relevant skills and inject their applicable instructions into the proper role prompt. Load the whole bundle only when all of it is genuinely relevant.

## Use

The skills work well as separate passes in one approved project:

> Use bounded-local-development and local-runtime-efficiency to inspect this project. Apply missing improvements within my approved scope. Use evidence-led-code-review for a separate self-review pass and project-learning-checklist for recurring defects. Preserve current permissions and qualified settings. Report implemented changes separately from measured performance gains. Ask before operations requiring new authorization.

You can also use one skill directly:

> Use verify-source-repetition to inspect the latest translated turn against its current source turn.

The instructions describe review and engineering practice; they do not grant authority to install packages, start services, access networks, change permissions, publish work or perform destructive operations. A host is responsible for permission enforcement.

## Validation

All six skills passed structural validation on 2026-12-11. Structural validation confirms folder and instruction shape; it does not establish model adherence or downstream performance.

The bundle should be adapted to the destination language, toolchain and project contract. It does not transfer fixed memory, response-size, retry, round or timeout limits from any one Gemma setup. Separate development and review prompts remain self-review unless the host provides genuinely independent roles or agents.

## License

Original code and documentation © 2026 Robbert Michel. Licensed under the [MIT License](LICENSE).

This is a personal project. It is not affiliated with or supported by my employer.

The project is provided as is, without warranty. Test it in a safe environment before relying on it.

If you use it, I'd love a comment saying where you're from—perhaps with a link to a nice photo of your pet, town or region. Think of it as modern postcardware 😊 This is an invitation, not a condition of use.

Feedback and suggestions are appreciated.

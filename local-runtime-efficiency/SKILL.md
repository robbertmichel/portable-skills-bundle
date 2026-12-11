---
name: local-runtime-efficiency
description: Tune a local model workflow for loaded-runtime reuse, stable prompt prefixes and measured caching, without copying hardware-specific settings or sacrificing role isolation.
---

# Local runtime efficiency

Inspect the installed backend and project configuration before changing runtime behavior. These are engineering guidelines, not permission to start services, read credentials or replace a model.

- Reuse the same loaded model for sequential tasks/roles using the same model alias. Avoid unload/reload solely for a role switch. Keep distinct role instructions, task context, request identities and permissions.
- Prefer one loaded runtime on constrained hardware. Two slots may add KV/cache and compute pressure; they do not automatically require two weight copies. Parallelism and simultaneously loaded different models require separate capacity and correctness qualification.
- Order prompts with stable system/policy instructions first, stable project facts next, changing task/source/feedback last. Do not put timestamps or random request IDs in reusable prefixes unless the model needs them. Preserve authoritative requirements and evidence; never trim them silently to improve cache hits.
- Where supported, explicitly request prompt caching. Keep tokenizer/counting and generation settings aligned. Backend compatibility must be verified; do not blindly add llama.cpp-specific fields to other providers. Shared weights do not guarantee KV-cache reuse across roles, sessions or model unloads, and cached context is not authority or durable memory.
- Persist summaries/checkpoints as aids, not substitutes for the authoritative task/history store. Include exact relevant evidence and retrieve source when needed instead of replaying every failed essay.
- Benchmark prompt processing, cached tokens when exposed, time to first token, generation speed, total latency and memory pressure separately. Record unavailable metrics as unavailable. Compare cold/warm turns and role alternation with fixed prompts; use repeated runs and medians.
- Qualify speculative decoding in isolation before enabling it. Compare a small edit against a new-code control, preserving reasoning, sampling, output checks and context. Small-edit speedups may not transfer to new code or thinking. Accept only with correct outputs and a measured benefit within the local memory policy.
- Detect actual hardware and retain qualified context/thinking settings. Do not import another laptop's memory cap, slot count, quantization or benchmark speeds. MoE CPU-offload settings apply only to compatible MoE architectures; they do not turn a dense model into MoE.

Make performance claims only after measurement. Preserve current configuration and an exact rollback path. Stop on uncertain runtime/model state; do not silently replay a request.

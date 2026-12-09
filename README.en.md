# free-model-rotation

**An agent skill (SKILL.md) that turns the three recurring pains of running on free LLM tiers into a system.**

Free tiers change without notice: models are discontinued, quotas shrink, quality drifts, and a gateway's "auto" routing can silently swap the model mid-job. This skill is the operating procedure from a setup that runs real work on free models only.

The skill itself is [SKILL.md](SKILL.md) — written for AI agents to read and follow directly.

## The pains it removes

| Pain | What the skill does |
|---|---|
| Tracking new free models and tier changes by hand | **A monthly survey procedure**: new releases, new/changed free tiers and terms (limits, commercial use, verification), verified against primary sources and fed into a candidate pool |
| Ad-hoc model switching; auto-routers failing you | **A pinned usage order**: roles mapped to 1st/2nd/3rd choices in one table, gateway "auto" forbidden, and measured swap rules (fail everything 2 weeks running → demote; discontinued → remove immediately; new models → 2 weeks on the bench before promotion) |
| Pitfalls you only learn by hitting them | **Anti-patterns and an adoption checklist**: announced ≠ released, smoke tests in your working language, and a token-frugal weekly benchmark (3 fixed micro-tasks, objective checks only) so the checking itself stays cheap |

## How it works

1. **Usage-order document** — the single source of truth (template: [templates/usage-order-template.md](templates/usage-order-template.md))
2. **Weekly benchmark** — fixed micro-tasks across every candidate route, results appended to a history file
3. **Swap rules** — decisions from measurements and production logs, never from launch announcements
4. **Monthly survey** — keeps the candidate pool fresh from primary sources

## What's new in v0.2 (2026-12-09)

- **Phased implementation plan** — fixes rolled out in order: Phase 1 (agent-side quick mitigations) → Phase 2 (gateway-side) → Phase 3 (systematisation)
- **Continuous improvement loop** — failure patterns and working config values are regularly collected from GitHub Issues, community channels and operational postmortems, and fed back into the skill and the order
- **Model status board** — each model's current state is shared in [STATUS.md](STATUS.md) (human-readable) and [status.json](status.json) (machine-readable). Unmeasured fields are explicitly marked 未確認, and the board states honestly that it is not real-time
- **Expanded benchmark metrics** — 429 rate, observed context-window limit, compression quality and speed. Compression models are managed as a separate pool
- **Error classification table** — rate limit / daily quota / context overflow / deterministic error, each with its handling

## Works with

- **AI agents**: Muse, Claude / Claude Code, Hermes Agent, OpenCode, ChatGPT, Gemini — any agent that can load a SKILL.md
- **Gateways / routers**: FreeLLMAPI, OpenRouter, LiteLLM, Groq, NVIDIA NIM (build.nvidia.com), Google AI Studio, Cloudflare Workers AI, Ollama (local) — any route with a free tier
- **Free models**: gpt-oss, Nemotron, GLM, Qwen, Llama, Mistral, Gemini free tiers — anything free that can change without notice

The procedure is product-neutral: a pinned usage order, a tiny benchmark, and measured swap rules work with any combination.

## Use

Drop `SKILL.md` into your agent's skill directory (Claude Code, Hermes Agent, Muse, …). It also reads fine as a plain operations manual for humans. Start by filling in the usage-order template for your gateway, roles and candidate models.

## Origin

Built and used daily in a Muse × Hermes Agent × Mac "AI staff" setup that runs on free tiers. Also included in the tools collection [muse-claude-hermes-mac-tools](https://github.com/tadshino/muse-claude-hermes-mac-tools); distributed standalone because the need stands on its own.

## License

MIT License.

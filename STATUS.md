# Model Status Board

> **This board is NOT real-time.** Updates occur only on (a) weekly benchmark runs, (b) observed failures during production. Fields without recent measurement are marked **未確認**. Do not rely on this for sub-minute routing decisions.

Last updated: **2026-12-09 20:52 JST**

## Current status

| Model | Role | Status | Last checked | Observed max input | 429 rate (24h) | Quota reset |
|---|---|---|---|---|---|---|
| glm-5.3-flash | primary | degraded | 2026-12-09 18:34 | 未確認 | 未確認 | 2026-12-10 01:24 (gateway soonest reset, observed 18:34) |
| gpt-oss-120b | fallback | degraded | 2026-12-09 15:40 | 未確認 | 未確認 | 未確認 |
| gemini-3.5-flash | compression aux (former, ops) | 未確認 | 2026-12-09 10:27 | 未確認 | 未確認 | 未確認 |
| qwen3.5:9b (Magnitude, local) | candidate local fallback | degraded | 2026-12-09 20:48 | 65,536 | 未確認 | — (local) |
| Qwen3.5-35B-A3B MoE (Magnitude, local) | candidate local fallback | 未確認 | 2026-12-09 20:50 | 65,536 | 未確認 | — (local) |
| Qwen3.5-4B (Magnitude, local) | stopgap final fallback (all profiles) | healthy | 2026-12-09 20:51 | 65,536 | 未確認 | — (local) |
| LFM3-1.7B (Magnitude, local) | candidate local fallback | healthy | 2026-12-09 16:57 | 8,192 | 未確認 | — (local) |
| openrouter:free (compression route, ops) | compression aux (current, ops only) | 未確認 | 2026-12-09 19:02 | 未確認 | 未確認 | 未確認 |

Machine-readable version: [status.json](status.json) (same data, same timestamps).

## Notes per model

- **glm-5.3-flash** — 2026-12-09 09:34 ops run: 106 calls, session input reached 235,913 tokens and completed (T-266). From the afternoon, 429s multiplied; at 18:34 the FreeLLMAPI gateway reported all models exhausted.
- **gpt-oss-120b** — Quota-type 400s (Cloudflare neuron budget) were misclassified as context overflow on 2026-12-09. Neuron budget 578/925 remaining at 15:40.
- **gemini-3.5-flash** — 20 req/day free-tier 429 observed 2026-12-09 10:27 (cooldown ~6.5h, recovery expected ~17:00). No measurement after 17:00, so current status is 未確認. Ops compression no longer uses it (switched to glm at 14:32, then to OpenRouter direct at 19:02).
- **qwen3.5:9b (Magnitude, local)** — Measured 2026-12-09 20:48 (scripted, no LLM session): loads at 64K context in ~120s once the 4B is stopped; decode 6.8 tok/s; inference RSS 5.21 GB. It cannot load while the 4B is resident (needs 7.2 GB, 6.3 GB free). Runs, but slow — the 4B remains the better stopgap. Ollama blobs cannot be read directly by Magnitude (tensor-split storage) — confirmed.
- **Qwen3.5-35B-A3B MoE (Magnitude, local)** — Loads at 64K in ~110s (SSD offload), but the first generation failed with insufficient_memory (~394 MB short, 0 available) on 2026-12-09 20:50. Verdict pending a generation retry with more headroom.
- **Qwen3.5-4B (Magnitude, local)** — Earlier trial: avg 30.0 tok/s, load ~180s, resident ~9.5 GB at 256K context (M1 MacBook Air 16 GB). Since 2026-12-09 evening it is wired as the temporary stopgap final fallback in the global config and every Hermes profile, served at 64K context with the drafter off (~10–12 tok/s in this configuration), and verified end-to-end through Hermes. Usable for summarization, extraction, classification, preprocessing and emergency fallback; not a main agent.
- **LFM3-1.7B (Magnitude, local)** — Avg 46.4 tok/s, ~1.4 GB. Context 8,192 is too small for agent sessions.
- **openrouter:free (compression route, ops)** — Switched 2026-12-09 19:02 in Phase 1 so compression no longer shares the main model's quota. Not yet verified in a real session; verification is the 2026-12-10 morning scheduled ops run.

## Change log

| Date | Change | Reason / source |
|---|---|---|
| 2026-12-09 | v0.2 published: phased plan (Phase 1–3), continuous improvement loop, status board, expanded bench metrics, error classification table | 2026-12-09 failures (gateway-wide 429, quota-400 misclassification, compression cascade, context-window mismatch, session bloat); failover-evolution + failover-practice investigations |
| 2026-12-09 evening | Qwen3.5-4B wired as temporary stopgap final fallback in all profiles; qwen3.5:9b and 35B-A3B MoE measured by script | Owner's order after a failed session burned ~3.4M tokens and exhausted the free quota; measurements recorded in the notes above |
| 2026-12-09 | Phase 1 applied to ops profile only: context cap 200K, compression → OpenRouter direct, retry values made explicit | v0.2 Phase 1 (Hermes-side immediate mitigations). Rollout to other profiles after ops verification |
| 2026-12-09 14:32 | Ops compression auxiliary gemini-3.5-flash → glm-5.3-flash (via FreeLLMAPI) | Gemini free-tier 20 req/day exhausted (observed 10:27) |
| 2026-12-08 | Local Ollama fallback removed from all Hermes profiles; ops OpenRouter credential repaired | 2026-12-08 morning ops run fell to local qwen3.5:9b and timed out |
| 2026-12-06 | v0.1 published as a standalone repo | Generic-skill GitHub publication |

## Unconfirmed items

- Qwen3.5-35B-A3B MoE (Magnitude) generation under offload — first attempt failed on memory at generation time; retry with more headroom pending
- 24h 429 rate for glm-5.3-flash / gpt-oss-120b (no rate measured as such)
- OpenRouter-direct compression route behaviour in a real session (verification: 2026-12-10 morning ops run)
- Observed (not catalog) context-window limits per model
- Benchmark history JSON (not yet created)

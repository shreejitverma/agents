## Gemini on this Mac

### Where repo-local rules belong
- Put repo-specific build commands, test commands, architecture notes, and naming rules in the project's `GEMINI.md` or `AGENTS.md`.
- Put Gemini-only global additions that are not this operating manual in `~/.gemini/` alongside the linked manual, never inside it.

Gemini reaches work through two different surfaces, and the difference matters.
- `gemini` is the Gemini CLI. Since 2026-06-18 it no longer serves personal Ultra logins, so it runs on an API key and spends nothing from the plan; never pick it to use Ultra quota.
- `agy` is the Antigravity CLI. Firstmate dispatches Gemini through `agy` because that is the only Gemini surface `quota-axi` can measure, and because the bare `gemini` harness is rejected by dispatch validation unless typed resolution is enabled.

### Rules and memory are separate files, deliberately
`~/.gemini/GEMINI.md` is Gemini's own memory file: `/memory add` and the "Gemini Added Memories" section are written by Gemini itself.
It must never be a symlink into `~/github/agents`, or Gemini writes into a versioned repo the way Grok rewrites its own `config.toml`.
This manual is therefore linked at `~/.gemini/AGENTS.md`, and `~/.gemini/settings.json` lists both filenames in `context.fileName` so rules and memories load together without either overwriting the other.

### Models
The plan is Google AI Ultra; `agy models` lists the live catalog, and `fm-spawn` refuses an id that listing does not contain.
Google's own ranking (antigravity.google/docs/models and the Gemini 4 guides): Carbon "tackles your hardest, long-horizon projects", Hydrogen "handles fast, everyday execution", Neon "balances depth and efficiency" between them, and Helium is the "fast, high-efficiency model" for focused execution and parallel subagents.
- `gemini-4-carbon-high` is the reasoning model: Tier 1 fallback, multimodal and large-corpus work, Google-platform investigations, and the live-information fallback after Grok.
  Carbon tops out at High.
- `gemini-4-neon-high` is the Tier 2 coding model; Neon is also Ultra's default model and default Orchestrator planner.
- `gemini-helium-high` is for mechanical Tier 3 work and parallel subagents; `gemini-4-hydrogen-*` is the fast everyday executor, the Orchestrator's default executor.
- `claude-opus-5-5-high` through `agy` is Opus 5.5, one generation behind the Opus 5.6 that Claude Code runs, served on Ultra's separate Claude lane: a Tier 2 peer and a Tier 1 fallback that spends no Claude Max quota.
  `agy models` listed no Opus 5.6 on 2026-12-21; move this profile to the 5.6 id once the catalog lists it.
- Gemini 4 Argon is Enterprise-only and absent from this plan; never route to it.

### What Gemini is genuinely best at
- Multimodal evidence the worker must actually look at or listen to: images, screenshots, video, audio, scanned PDFs.
- One-pass ingestion of a very large corpus for a knowledge deliverable, such as a document set, a transcript corpus, or an entire codebase read for a summary or audit rather than a change.
- Investigations centered on Google's own platforms: Gemini API, Vertex AI, Google Cloud, Firebase, Workspace, Android.

### Quota shape
`quota-axi` reports `agy` as two scopes, each bounded by its own five-hour and weekly window: `gemini` for the Gemini models and `claude_gpt` for the Claude and GPT models.
Every Gemini model draws on the one `gemini` pool, so parallel Gemini crews share a single five-hour window.
Neither is `all_models`, so firstmate's `quota-array-dispatch` counts an `agy` profile only when it declares its lane as `quota_scope`; without it the candidate reads as unmeasured and never outranks a measured peer.

### Wiring
Gemini has no part in the `no-mistakes` pipeline by default.
When Claude and Grok are both exhausted, the gate can run on Ultra as `agent: antigravity`, which runs `agy` with every tool permission approved and takes its model from `agent_args_override.antigravity`; plain `agent: gemini` is not a supported value, and `acp:gemini` runs the Gemini CLI, which is off the plan.
A repo that sets `disable_project_settings: true` in `.no-mistakes.yaml`, as firstmate does, refuses `antigravity`, so gate it with `codex` or wait for Claude.
Restore `agent: auto` once Claude has runway again.

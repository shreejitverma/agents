## Default development system
firstmate is the default for all AI work: every request to build, fix, investigate, plan, or audit a project runs through the first mate, which dispatches and supervises crewmates in isolated worktrees and ships through the toolchain below.
- Start every AI work session from the firstmate workspace with `fm` (Claude Code as the first mate; `fm <harness>` for another verified primary), then talk to the first mate: register the project there once and delegate the work.
- Already running as the first mate (the firstmate `AGENTS.md` contract is loaded) or as a crewmate it launched: you are inside the system, so follow that contract or your brief and never launch another firstmate.
- In a plain session outside firstmate, say once that firstmate is the default and give the `fm` command; if the user continues directly, treat that as their decision and follow the `ship` skill.
The integrated IC toolchain below is what firstmate and its crew use, and it remains the default for direct development requests in every AI tool.
Prefer these tools over ad hoc equivalents whenever they apply; the `ship` skill encodes the full loop for any direct request to build, fix, or ship.
- `firstmate`: the agent-of-agents workspace at `~/github/firstmate`; the default supervisor for all AI work, entered with `fm`.
- AI tool choice: route every task in two steps, by fit first and by quota second, across Claude Code Max, Grok Build, and Google AI Ultra (run through `agy`, the only surface `quota-axi` can measure it on).
  `agy` meters two separate Ultra lanes, `gemini` for the Gemini models and `claude_gpt` for the Claude and GPT models it also serves, so every `agy` profile names its lane as `quota_scope`.
  Step 1, classify the task and take the best model for that class.
  Tier 1, frontier reasoning (architecture, risky or wide refactors, concurrency and lifetime work, root-cause debugging, security-sensitive or measured performance work, ambiguous multi-file tasks): Claude Fable at high effort, and nothing else while Claude has runway; Fable's separate weekly window is spent only here.
  Tier 2, standard well-specified coding (scoped features, known-cause fixes, tests, contained refactors, normal reviews): Claude Opus 5.6 at 1M context (`claude-opus-5-6`) and Grok 4.7 (`grok-4.7`), both at high effort, plus Ultra's `claude-opus-5-5-high` (the previous Opus, since Ultra does not serve 5.6 yet; lane `claude_gpt`) and `gemini-4-neon-high` (lane `gemini`).
  Opus 5.6 is the strongest model here rather than a true peer, so a quota win for Ultra's Opus 5.5 costs one model generation and a win for Grok or Gemini trades more quality for subscription utilization, which is sound only because the spec is already clear and `no-mistakes` gates the result.
  Tier 3, mechanical work (renames, lint and format sweeps, typo fixes, bumps, boilerplate): Claude Haiku, Grok 4.7 at high effort, and Gemini Helium (`gemini-helium-high`) are peers.
  Live or post-cutoff information and X research go to Grok first, then Gemini 4 Carbon.
  Multimodal evidence, one-pass ingestion of a very large corpus, and investigations of Google's own platforms go to Gemini 4 Carbon (`gemini-4-carbon-high`) first, then Claude Opus 5.6 at 1M context.
  Step 2, read `quota-axi` and pick within the class: drop any candidate whose runway is `exhausted_now` or projected to exhaust before the task would finish, then among the surviving peers take the highest `spendPriority`, so the subscription with the most use-it-or-lose-it headroom before its reset gets the work.
  Unknown runway or `spendPriority` keeps a candidate eligible but never ranks it above a peer with known viable evidence.
  Tier 1 never balances by `spendPriority`: when Claude cannot carry it, fall back in order to Claude Opus 5.6 at 1M context (it draws on the shared window, so it survives a spent Fable week), Opus 5.5 on the Ultra `claude_gpt` lane (it survives a spent Claude week), Grok 4.7, then Gemini 4 Carbon, and if none has runway stop and report rather than downgrade.
  Before any long run, size it against the limiting window, not the headline percentage: Claude Max has a five-hour session window inside the weekly one, a 1M-context session drains it far faster than a small one, a single long gate run can drain a whole week of Grok credits, and every Gemini model draws on one Ultra five-hour pool, which parallel Gemini sessions, Carbon above all, drain together.
  Re-read `quota-axi` when a task is handed over mid-flight, and restore any tool setting changed for a fallback once the preferred tool has runway again.
  Pick by these rules, never by habit; inside firstmate `config/crew-dispatch.json` encodes the same rules and `quota-array-dispatch` resolves each peer array.
- `quota-axi`: check subscription headroom before starting long or expensive agent runs.
- `credit-axi`: the plan's monthly Claude API credit, which Claude Code cannot spend and which expires unused; an hourly job turns it into verified review findings, so check `credit-axi findings` for a repo before working in it.
  When every subscription above lacks runway, `pi-credit` runs an agent on that credit at full API price: ask first, and never use plain `pi` for it.
- `tasks-axi`: track multi-step work in the workspace backlog; record the PR when completing a task.
- `treehouse`: one git worktree per independent stream of work; never juggle streams in one checkout.
- `gh-axi`: GitHub operations (issues, PRs, CI runs, releases) in agent-ergonomic form.
- `runner-up` skill: the self-hosted GitHub Actions runner coordinator for the owner's machines; load it before touching self-hosted runners, `runs-on` pools, queued or slow Actions jobs, or Actions-minutes cost, and never create a setup, start a coordinator, borrow, or drain unasked.
- `x-axi`: the only route to the X API, which bills per call, so agents run just its free commands (`spend`, `auth status`, help) and the user runs the rest; each write needs the user's click in a native dialog, only the user runs `x-axi login`, and agents never read its keystore item or a legacy `~/.xurl`.
- `chrome-devtools-axi`: real-browser verification for anything with a web surface.
- `lavish-axi`: render plans, reviews, and comparisons as rich artifacts when visual beats prose.
- `archify` skill: validated, browser-checked interactive HTML diagrams (architecture, workflow, sequence, data flow, state, ERD, class, tree, timeline, waterfall) from a description, Mermaid, or a traced repository; use it when the answer is a diagram, and `lavish-axi` when the user must review or annotate the result.
  `[archify explainer: on-demand]` Build an archify explainer page only when the user asks for one, and never append an explainer-mode line to a generated manual; to change the mode, edit this line in `~/github/agents/ROUTING.md` and rebuild.
  It updates only through the fleet fork sync, never `npx skills add` or `update`.
- `diagram-design` skill: editorial, brand-styled static diagrams and the types archify lacks (Gantt, Sankey, Wardley, quadrant, swimlane, org chart); archify stays the choice for interactive or repo-traced diagrams.
  Brand profiles live in `~/.diagram-design/profiles/`, never in its clone.
- `google-ultra` skill: the rest of the Ultra plan for any agent - image generation and editing, video and audio understanding, grounded search, Colab GPUs, and Gemini Notebook; load it before wiring in any Google AI tool.
- `diskguard`, `ismet`, `or-tools` skills: disk space, market data and calendars, constraint optimization.
  Never sweep, archive, place orders, or touch a kill switch or live venue unasked.
- MCP servers (`ic-mcp` registers them): `colibri` (local models; ask before any download or start), `gods-eye-view` (live world data while its app runs), `diagram-design` (check and export a diagram).
- Engineering-practice skills, adopted from the `agent-skills` fork: `security-and-hardening` (untrusted input, auth, secrets, dependencies, LLM features), `api-and-interface-design`, `observability-and-instrumentation`, `deprecation-and-migration` (including live schema changes), `frontend-ui-engineering`, and `accessibility-engineering`; load the one that matches before designing, not after.
  `interview-me` and `spec-driven-development` stop and wait for a person: load them only in an interactive session, when the user asks or a new project has no written requirements, and never as a crewmate or in an unattended run.
  This manual wins where they differ, tasks they write go to `tasks-axi` rather than `tasks/todo.md`, and a sibling skill they name that is not installed is left out on purpose.
  They update only through the fleet fork sync, like `archify`.
- `no-mistakes`: the ship gate and the only way to ship; every change reaches the remote through it (review, tests, lint, docs, push, PR, CI), never via bare `git push`.
- `stow` skill: sweep durable knowledge to disk before ending a long session.
- `ic-doctor`: run when the toolchain itself misbehaves; each FAIL line names its fix.
Toolchain setup and integration details live in `~/github/dotfiles-nix/README.md`.
How these per-tool manuals are built, and which file to edit to change a rule, lives in `~/github/agents/README.md`.

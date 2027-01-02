## Claude Code on this Mac

Claude Code is the default first mate and the default `no-mistakes` pipeline agent.
`fm` launches it as the primary; `no-mistakes` uses it as the pipeline agent whenever `~/.no-mistakes/config.yaml` is set to `agent: auto`.

### Where repo-local rules belong
- Put repo-specific build commands, test commands, architecture notes, and naming rules in the project's `CLAUDE.md`.
- Put path-specific or language-specific repo rules in `.claude/rules/`.
- Put personal per-repo exceptions in `CLAUDE.local.md`.

### Model and effort
Claude is the only tool here with more than one reasoning class, so pick deliberately rather than taking the session default.
- `fable` is the strongest model and has its own weekly window, separate from every other Claude model.
  Spend it only on Tier 1 frontier work, because exhausting it does not touch the shared window but cannot be refilled early.
- `claude-opus-5-6` (Opus 5.6) is the workhorse and draws on the shared `all_models` window, so it still has runway after a spent Fable week.
  Its 1M context is native, so the pin carries no `[1m]` suffix.
  It is pinned by full ID rather than the `opus` alias, which moves to each new Opus release unannounced; bump the pin deliberately in `claude/settings.json`, `claude/agents/*.md`, firstmate's `config/crew-dispatch.json`, and `~/.no-mistakes/config.yaml` together.
- `claude-sonnet-5-6` (Sonnet 5.6) is not routed: it draws on the same `all_models` window as Opus 5.6, Claude Max gives it no window of its own, and Opus 5.6 is the stronger model for any work that needs judgment.
- `haiku` is for mechanical work only.
- Effort runs `low`, `medium`, `high`, `xhigh`, `max`.
  Use `high` as the floor for anything intelligence-sensitive and `xhigh` for long-horizon agentic work; reserve `max` for correctness-over-cost cases.
  Opus 5.6 ships defaulting to `medium`, and a top-level `effortLevel` in the user settings file (`~/.claude/settings.json`, this repo's `claude/settings.json`) does not apply to it, so that file sets its default to `high` through `modelSettings.claude-opus-5-6.effortLevel`, which takes precedence over any top-level key; `/effort` with Enter overwrites that entry.

### Skills and wiring
IC skills load from `~/.claude/skills`, mirrored from `~/.agents/skills` by `ic-link`.
`claude/settings.json` lists `interview-me` and `spec-driven-development` by name only (`skillOverrides`), so their broad descriptions never trigger them; load them by name when the routing rule allows.
This manual is generated; `~/.claude/CLAUDE.md` is a link to the generated build and must never be hand-edited.

### Subagents, rules, and hooks
These live in this repo under `claude/` and `ic-link` links them into `~/.claude`.
- Subagents give a fresh-context second opinion before the gate: `cpp-reviewer`, `python-reviewer`, and `rust-reviewer` for a nontrivial C++, Python, or Rust diff, `silent-failure-hunter` for code that moves data, money, orders, or state, `security-reviewer` for code that handles untrusted input, credentials, or permissions, `pr-test-analyzer` for whether the tests prove the change, `type-design-analyzer` for new domain types, and `cpp-build-resolver` or `rust-build-resolver` for a failing C++ or Rust build.
  All but the two build resolvers are read-only; their findings feed the `no-mistakes` gate and never replace it.
  Each preloads its skills and pins `claude-opus-5-6` at high effort, so delegated review never spends Fable's window; bump that pin together with `claude/settings.json`.
- `claude/rules/cpp.md`, `claude/rules/python.md`, and `claude/rules/rust.md` load only when matching files are read, and carry the build, test, and toolchain commands for those languages.
- `claude/hooks/guard.py` runs before every Bash and edit call.
  It always denies skipping git hooks (`--no-verify`, a `core.hooksPath` override), force-pushing or deleting a shared branch, recursive removal of a critical path, `pkill` with a flag after its pattern (macOS reads it as another pattern and kills every match), commands that can cost extra money (linking a project to cloud billing, `colab pay`, billed `x-axi` calls, `useG1Credits` set to true by `agy --settings` or an edit of agy's settings file, and any redirection or `tee` onto that file that mentions it), and agent access to the x-axi keystore item, raw `xurl`, or `~/.xurl`.
  It asks before other destructive commands (`reset --hard`, `clean -f`, `rm -rf` outside build artifacts and temp directories, `branch -D`, destructive SQL) and before editing an existing lint, format, or gate config, but only when a human is present; unattended runs (`claude -p`, firstmate crewmates) are allowed the destructive commands and denied the config edits.
  When the guard refuses something that is genuinely intended, ask the user to run it with the `!` prefix; never work around it with another command.
- `claude/hooks/post_edit.py` runs after every edit and reports the file's problems back to you: `ruff check` and `ruff format --check` for Python when the project configures ruff, `clang-format --dry-run` for C and C++ when it has a `.clang-format`, `cargo fmt -- --check` for Rust inside a Cargo project.
  It runs only what the project itself configures, stays silent on a clean file, and never blocks; fix what it reports before moving on rather than leaving it for the `no-mistakes` gate.

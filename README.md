# fable-skills

Claude Code skills for planning, implementing, debugging, orchestrating, and reporting with evidence discipline.

The content was distilled by Claude Fable 5 from its own working discipline and pressure-tested against Claude Opus subagents (see [TESTING.md](TESTING.md)). The 2026-09 revision cut it by about 40% for current models such as Opus 5.5. Rules that only told the model how to reason, and the anti-rationalization tables, are gone. What remains are the rules that make the model go get evidence (baselines, watching a test fail, re-running a worker's gate, exercising the original repro) plus facts about how agents behave in practice. Neither of those is something a stronger reasoner supplies on its own. The pre-trim version, aimed at smaller models, is tagged `v1-full`.

## The skills

| Skill | Load it when |
|---|---|
| [fable-planning](skills/fable-planning/SKILL.md) | Starting any non-trivial task, before writing code — especially under pressure to "just start" |
| [fable-implementing](skills/fable-implementing/SKILL.md) | Executing an approved change, before the first edit |
| [fable-debugging](skills/fable-debugging/SKILL.md) | Any bug, failure, or unexpected behavior, before attempting a fix |
| [fable-orchestrating](skills/fable-orchestrating/SKILL.md) | Fanning work out to worker agents, and reviewing what they return |
| [fable-reporting](skills/fable-reporting/SKILL.md) | About to claim done / fixed / passing, or handing work back |

They chain: **planning → implementing → reporting**, with **debugging** whenever behavior surprises you and **orchestrating** wrapping implementing when the work fans out to agents.

The common spine is evidence discipline: every claim is either *confirmed* (and names its evidence — a file:line, a command, an output) or *inferred* (and says so). Baselines are recorded before work starts, so "no regressions" means a diff between two numbers rather than a feeling.

## Install

Skills are plain directories; put them where your Claude Code discovers personal skills (`~/.claude/skills/`).

**Copy** (simplest):

```bash
cp -r skills/* ~/.claude/skills/
```

**Link** (repo stays the source of truth):

```powershell
# Windows — junctions, no admin rights needed
Get-ChildItem skills | ForEach-Object {
  New-Item -ItemType Junction -Path "$HOME\.claude\skills\$($_.Name)" -Target $_.FullName
}
```

```bash
# macOS / Linux
for s in skills/*/; do ln -s "$(pwd)/$s" ~/.claude/skills/"$(basename "$s")"; done
```

## Coexisting with superpowers

If you run the [superpowers](https://github.com/obra/superpowers) plugin, four of its skills overlap this set (`writing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`). Both sets are safe to have installed, but on a given task the two will compete for the same trigger; pick one set as the default for a machine or project, or scope by task type. fable-skills is self-contained — it does not require superpowers — and deliberately trades superpowers' strict rituals (e.g. mandatory test-first with delete-and-restart) for judgment-scaled rules (tests ship with the feature; a test you never saw fail proves nothing).

## License

MIT — see [LICENSE](LICENSE).

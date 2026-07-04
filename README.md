# fable-skills

Claude Code skills that teach fast, inexpensive models to plan, implement, debug, orchestrate, and report with the discipline of Anthropic's most careful frontier models.

The content was distilled by Claude Fable 5 from its own working discipline, hardened with anti-rationalization patterns in the style of [obra's superpowers](https://github.com/obra/superpowers), and pressure-tested against Claude Opus subagents before release (see [TESTING.md](TESTING.md)).

## The skills

| Skill | Load it when |
|---|---|
| [fable-planning](skills/fable-planning/SKILL.md) | Starting any non-trivial task, before writing code — especially under pressure to "just start" |
| [fable-implementing](skills/fable-implementing/SKILL.md) | Executing an approved change, before the first edit |
| [fable-debugging](skills/fable-debugging/SKILL.md) | Any bug, failure, or unexpected behavior, before attempting a fix |
| [fable-orchestrating](skills/fable-orchestrating/SKILL.md) | Fanning work out to worker agents, and reviewing what they return |
| [fable-reporting](skills/fable-reporting/SKILL.md) | About to claim done / fixed / passing, or handing work back |

They chain: **planning → implementing → reporting**, with **debugging** whenever behavior surprises you and **orchestrating** wrapping implementing when the work fans out to agents.

The common spine is evidence discipline: every claim is either *confirmed* (and names its evidence — a file:line, a command, an output) or *inferred* (and says so). Baselines are recorded before work starts, so "no regressions" means a diff between two numbers rather than a feeling. The rest is armor against the ways models rationalize under pressure — each skill ends with the exact escape-thoughts observed in testing, and what's wrong with them.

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

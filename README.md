# Animation References

Choose and compare animation looks from real, sourced references instead of argued-in-the-abstract descriptions.

![validate](https://github.com/Smaraputra/animation-references/actions/workflows/validate.yml/badge.svg)

## Why

Style decisions get made from memory and adjectives, then defended as if they were viewed. A still thumbnail hides the texture and timing that are the look, and other people's work gets copied past its license. This skill makes the recommendation come from what was actually viewed, with the source and its terms recorded.

## What it does

- Gathers a small set of real, viewable references, stills plus motion clips, from sources the user can open, each carrying its URL and license.
- Recommends only from what was viewed: the still at full size and a pulled frame from the motion clip, with each recommendation naming exactly what was looked at.
- Presents options numbered so the user answers by number rather than re-litigating descriptions.
- Applies fit rules: a settled brand look stays, references serve new looks and technique, and numbers measured on other people's work are leads, not specs.
- Enforces rights rules: reference material is for study, not redistributed, committed, or fed to a generator, and anything that ships is written fresh.

## When it kicks in

- "Show me a few animation styles we could use for the explainer."
- "What should the look of this brand film be?"
- "How is that transition effect usually done?"
- "Find me references before you write the shader."

## Install

With the skills CLI (sends anonymous telemetry unless `DISABLE_TELEMETRY=1` is set):

```bash
npx skills add Smaraputra/animation-references        # this project
npx skills add Smaraputra/animation-references -g     # all projects
```

With Claude Code, as a plugin:

```text
/plugin marketplace add Smaraputra/agent-skills
/plugin install animation-references@smaraputra-skills
```

Manually, copy `skills/animation-references/` into `~/.claude/skills/`, `~/.agents/skills/`, or a project's `.agents/skills/` directory.

## Requirements

None beyond an agent that reads Agent Skills and can view images.

## What's inside

```text
skills/animation-references/
  SKILL.md    gathering, recommending, fit, rights and technique-lookup rules
```


## License

MIT

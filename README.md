# Animation References

<p align="center"><img src="docs/images/banner.png" alt="Hand-drawn banner reading Animation References, beside a film strip with numbered frames." width="800"></p>

<p align="center">
<a href="https://github.com/Smaraputra/animation-references/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/Smaraputra/animation-references/validate.yml?branch=main&style=flat-square&label=CI&labelColor=111111" alt="CI"></a>
<a href="https://github.com/Smaraputra/animation-references/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Smaraputra/animation-references?style=flat-square&labelColor=111111&color=555555" alt="License: MIT"></a>
<a href="https://github.com/Smaraputra/animation-references/commits/main"><img src="https://img.shields.io/github/last-commit/Smaraputra/animation-references?style=flat-square&labelColor=111111&color=555555" alt="Last commit"></a>
<a href="https://agentskills.io/specification"><img src="https://img.shields.io/badge/Agent_Skills-spec-555555?style=flat-square&labelColor=111111" alt="Agent Skills spec"></a>
<a href="https://github.com/Smaraputra/agent-skills#install"><img src="https://img.shields.io/badge/Claude_Code-plugin-555555?style=flat-square&labelColor=111111" alt="Claude Code plugin"></a>
<a href="https://developers.openai.com/codex/skills"><img src="https://img.shields.io/badge/Codex-skills-555555?style=flat-square&labelColor=111111" alt="Codex skills"></a>
</p>

Choose and compare animation looks from real, sourced references instead of argued-in-the-abstract descriptions.

## Why

<p align="center"><img src="docs/images/how-it-works.png" alt="Flow diagram: gather references, check URL and license, still and frame, numbered options, write fresh." width="800"></p>

Style decisions get made from memory and adjectives, then defended as if they were viewed. A still thumbnail hides the texture and timing that are the look, and other people's work gets copied past its license. This skill makes the recommendation come from what was actually viewed, with the source and its terms recorded.

## What it does

<p align="center"><img src="docs/images/before-after.png" alt="Before-and-after panels: what goes wrong without the skill and what it does instead." width="800"></p>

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

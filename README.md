# freds-claude

A minimal skills repo installable as a [Claude Code](https://claude.com/claude-code) plugin.

## Install

In Claude Code:

```
/plugin marketplace add sjfrhafe/freds-claude
/plugin install freds-skills@freds-claude
```

Verify with: ask Claude for a "QA review" — the `quality-assurance` skill should kick in.

## Adding skills

Drop a new folder under `skills/` containing a `SKILL.md` with `name` and `description` frontmatter. That's it.

## Recommendations

Skills from others that I can recommend:

- [ponytail](https://github.com/DietrichGebert/ponytail) — forces the laziest solution that actually works: YAGNI, stdlib first, shortest diff wins.
- [grill-me](https://github.com/mattpocock/skills) (from Matt Pocock's skills repo) — makes the agent interview you relentlessly about a plan before writing any code.

## Disclaimer

Use at your own risk. I am not responsible for any problems, damage, or data loss caused by this repo, its skills, or anything installed from it. The same goes for the recommended third-party skills above — they are not mine, and I am not responsible for them either. No warranty of any kind.

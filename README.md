# Roans Skill Hub

Every skill in one repo, so a new machine takes one clone. My own skills (`Roans-*`)
are a copy of their own repo, where the releases and tags live. Third-party skills
are copied as **only the skill folders** (SKILL.md plus scripts/agents), never the
whole upstream repo and no duplicate copies.

| Folder | What it is |
| --- | --- |
| `Roans-Writing-Style-Skill` | Writes text in my voice, with a style checker that counts the leftovers |
| `Roans-Hanze-Document-Skill` | Formats documents the way the Hanze teachers expect |
| `Roans-Notion-Skill` | Patches Notion pages without overwriting the whole page |
| `Roans-Terminal-Screenshot-Skill` | Renders real terminal output as a PNG screenshot for proof |
| `guillaumemeyer/watermarks-remover` | Third party tool by Guillaume Meyer (MIT) that strips AI watermarks from content you own |
| `heydamir/unslop` | Third party skill by heydamir (CC BY 4.0): makes AI-built UIs stop looking slop |
| `xqc/` | Third-party xQc skills from [mathlance/xqc-slop-prompts](https://github.com/mathlance/xqc-slop-prompts), only the skill folders: `swarm-it`, `zerg-it`, `hallucinate`, `megacook`, `do-the-git-thing`, `gauntlet-loop`, `see-the-guys`, `youre-fired` |

## Using

Clone this repo and take the folder you need:

```bash
git clone https://github.com/roanh47/Roans-Skill-Hub.git
cp -R Roans-Skill-Hub/Roans-Terminal-Screenshot-Skill ~/skills/
```

## Updating

The folders are copies, not submodules. When a skill changes, fetch its own repo
again and replace the folder. That keeps the tag workflow in the separate repos
working.

The `guillaumemeyer/`, `heydamir/` and `xqc/` folders belong to someone else.
Updates come from upstream: [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover),
[heydamir/unslop](https://github.com/heydamir/unslop) and
[mathlance/xqc-slop-prompts](https://github.com/mathlance/xqc-slop-prompts) (`skills/` → `xqc/`).
Note: xqc-slop-prompts has no license file upstream; it is copied only as the skill
folders, with this source noted.

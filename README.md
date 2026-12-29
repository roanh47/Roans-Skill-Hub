# Roans Skill Hub

Every skill in one repo, so a new machine takes one clone. My own skills (`Roans-*`)
are a copy of their own repo, where the releases and tags live. Third-party skills
are copied as **only the skill folder** (SKILL.md plus scripts/agents), never the
whole upstream repo and no duplicate copies.

| Folder | What it is |
| --- | --- |
| `Roans-Writing-Style-Skill` | Writes text in my voice, with a style checker that counts the leftovers |
| `Roans-Hanze-Document-Skill` | Formats documents the way the Hanze teachers expect |
| `Roans-Notion-Skill` | Patches Notion pages without overwriting the whole page |
| `Roans-Terminal-Screenshot-Skill` | Renders real terminal output as a PNG screenshot for proof |
| `guillaumemeyer/watermarks-remover` | Third party tool by Guillaume Meyer (MIT) that strips AI watermarks from content you own |
| `heydamir/unslop` | Third party skill by heydamir (CC BY 4.0): makes AI-built UIs stop looking slop |
| `lucifertrj/swarm` | Third party skill by lucifertrj (MIT, uit [xqcstack](https://github.com/lucifertrj/xqcstack)): **swarm** — splitst werk op en laat parallelle agents het doen |
| `sennett-lau/zerg` | Third party skill by sennett-lau (MIT, uit [xqc-skills](https://github.com/sennett-lau/xqc-skills)): **zerg** — 10× de swarm |
| `sennett-lau/hallucinate` | Third party skill by sennett-lau (MIT, uit [xqc-skills](https://github.com/sennett-lau/xqc-skills)): **hallucinate** — creatieve richting op een losse brief |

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

The `guillaumemeyer/`, `heydamir/`, `lucifertrj/` and `sennett-lau/` folders belong to someone else.
Updates come from upstream: [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover),
[heydamir/unslop](https://github.com/heydamir/unslop), [lucifertrj/xqcstack](https://github.com/lucifertrj/xqcstack)
(`skills/swarm`) and [sennett-lau/xqc-skills](https://github.com/sennett-lau/xqc-skills)
(`skills/zerg`, `skills/hallucinate`). The xQc set is three folders:
`lucifertrj/swarm`, `sennett-lau/zerg`, `sennett-lau/hallucinate`.

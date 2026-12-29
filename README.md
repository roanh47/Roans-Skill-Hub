# Roans Skill Hub

Every skill in one repo, so a new machine takes one clone. Each folder is a copy
of its own repo, where the releases and tags live.

| Folder | What it is |
| --- | --- |
| `Roans-Writing-Style-Skill` | Writes text in my voice, with a style checker that counts the leftovers |
| `Roans-Hanze-Document-Skill` | Formats documents the way the Hanze teachers expect |
| `Roans-Notion-Skill` | Patches Notion pages without overwriting the whole page |
| `Roans-Terminal-Screenshot-Skill` | Renders real terminal output as a PNG screenshot for proof |
| `guillaumemeyer/watermarks-remover` | Third party tool by Guillaume Meyer (MIT) that strips AI watermarks from content you own |
| `heydamir/unslop` | Third party skill by heydamir (CC BY 4.0): makes AI-built UIs stop looking slop |
| `sennett-lau/xqc-skills` | Third party skill pack by sennett-lau (MIT): **zerg** (10× the swarm) and **hallucinate** (creative direction) |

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

The `guillaumemeyer/`, `heydamir/` and `sennett-lau/` folders belong to someone else. They keep
their own LICENSE and are copied here unchanged, so take updates from
[guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover)
and [sennett-lau/xqc-skills](https://github.com/sennett-lau/xqc-skills) and
[heydamir/unslop](https://github.com/heydamir/unslop). The two
Hermes skills are `sennett-lau/xqc-skills/skills/zerg` and `.../skills/hallucinate`.

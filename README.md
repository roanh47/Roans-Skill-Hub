# Roans Skill Hub

Alle skills in één repo, zodat je ze in één keer binnenhaalt. Elke map is een
kopie van een eigen repo, daar staan ook de releases en de tags.

| Map | Waar het voor is |
| --- | --- |
| `Roans-Writing-Style-Skill` | Tekst schrijven in mijn stem, met een stijlcontrole-script |
| `Roans-Hanze-Document-Skill` | Documenten opmaken zoals de Hanze-docenten het verwachten |
| `Roans-Notion-Skill` | Notion-pagina's aanpassen zonder de hele pagina te overschrijven |
| `Roans-Terminal-Screenshot-Skill` | Terminal-output als PNG-screenshot voor bewijs |

## Gebruiken

Clone deze repo en pak de map die je nodig hebt:

```bash
git clone https://github.com/roanh47/Roans-Skill-Hub.git
cp -R Roans-Skill-Hub/Roans-Terminal-Screenshot-Skill ~/skills/
```

## Bijwerken

De mappen zijn kopieën, geen submodules. Verandert een skill, dan haal je die
losse repo opnieuw op en kopieert de map opnieuw. Zo werkt de tag-workflow in de
losse repo's gewoon door.

# waitwhat

Un skill pour Claude Code qui relit les scripts de vidéos YouTube en français et vérifie qu'ils respectent le principe du **« Wait… What? »** : chaque phrase referme la question ouverte juste avant et en ouvre une nouvelle, ce qui donne au spectateur une raison de rester jusqu'à la phrase suivante.

Le principe vient d'un [reel des Seo Brothers](https://www.instagram.com/reel/Dgv6I7KR4gw/). Les critères de relecture s'appuient surtout sur la méthode de George Blackman, complétée par d'autres experts de l'écriture de scripts YouTube (voir [research/](research/curiosite-scripts-youtube.md)).

## Installation

```bash
git clone https://github.com/guillaume-murat/waitwhat ~/.claude/skills/waitwhat
```

## Utilisation

Dans Claude Code :

```
/waitwhat chemin/vers/mon-script.md
```

ou `/waitwhat` suivi du script collé. Le skill demande le titre, la miniature et le format s'il ne les a pas.

Il rend un rapport avec :

- un verdict par partie (accroche, segments, fin) ;
- la carte de la chaîne de boucles : ce que chaque phrase referme et ouvre, et où la chaîne casse ;
- les problèmes classés par gravité, avec la phrase en cause, le critère et une réécriture proposée ;
- les points forts à garder.

Le skill ne se déclenche que par la commande `/waitwhat`.

## Contenu

- `SKILL.md` : le déroulé de la relecture.
- `references/principe.md` : le principe et la mécanique setup → tension → payoff.
- `references/criteres.md` : les 32 critères de relecture et les garde-fous.
- `research/` : la recherche sur les sources, et la transcription du reel.

## Licence

MIT

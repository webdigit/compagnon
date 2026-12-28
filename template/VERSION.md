# Version du gabarit

Cette instance déclare de quelle version du gabarit **compagnon** elle est née, et l'historique de
ses migrations. Ce fichier est lu au démarrage de toute migration : sans lui, on ne sait pas d'où
partir.

Gabarit : compagnon
Version courante : <VERSION D'ORIGINE, ex. 0.3.0>
Dépôt de référence : `https://github.com/webdigit/compagnon.git`
Copie locale : `<chemin, si le dépôt est cloné à côté>`
Instance : `<nom de l'agent>`, `<opérateur>`, `<organisation>`
Posée le : `<jj/mm/aaaa>`
Alignée sur : `<étiquette, ex. v0.5.6>` au commit `<sha court>`
Écran : `posé, version <x.y.z>` ou `non posé`

> **Forme fixe, lue par AIOS et l'écran** (FORMAT.md du gabarit, section 5bis) : une clé par ligne,
> en début de ligne, sans puce ni gras, puis ` : ` et la valeur. `Version courante` porte le numéro
> seul, `x.y.z`, sans `v` ni accent grave. On change la valeur, jamais la clé.

## Comment se mettre à jour

Sur demande de l'opérateur (« mets-toi à jour par rapport au gabarit »), récupérer les étiquettes du
dépôt, identifier la plus haute version publiée, lire son `MIGRATIONS.md` **à cette étiquette**
(`git show <tag>:MIGRATIONS.md`, jamais l'arbre de travail), et appliquer **dans l'ordre** toutes les
migrations postérieures à la version ci-dessus.

Sans clone local, le même texte se lit par le web, à la même étiquette :
`https://raw.githubusercontent.com/webdigit/compagnon/refs/tags/<tag>/MIGRATIONS.md`. Voir la section
« Sans dépôt local » du `MIGRATIONS.md` du dépôt.

La migration touche la **structure**, jamais le **contenu**. Elle est appliquée par l'agent qui lit
les notes, jamais par un script (compagnon P11). Puis mettre ce fichier à jour, y compris la ligne
**Alignée sur**, et **lister ce qui a été touché**. Une migration silencieuse est une réécriture.

## Historique

| Date | De → vers | Ce qui a été fait |
|---|---|---|
| `<jj/mm/aaaa>` | (aucune) → `<version>` | Pose initiale de l'instance. |

> **Plafond : 12 Ko**, lu à chaque session (NOYAU §5, « La lecture de run et son budget »). À la
> rotation, sortent sans nouvel accord les lignes d'historique au-delà des cinq dernières, puis, par
> la délégation « Tri de volume », les plus anciennes des cinq. Jamais la dernière, ni un écart assumé.

## Écarts assumés par rapport au gabarit

Aucun à ce jour. Si cette instance diverge volontairement du gabarit sur un point, il se note ici,
avec sa raison. **Un écart non écrit est un écart qui sera écrasé à la prochaine migration.**

## Rotations

> Une ligne par rotation : `<jj/mm/aaaa> : <ce qui est sorti> → <chemin du fichier de rotation>`
> (NOYAU §5, « La lecture de run et son budget »). Un renvoi vers une entrée sortie reste valable
> par cette ligne.

_Aucune._

[fin de VERSION.md]

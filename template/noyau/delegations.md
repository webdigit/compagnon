# NOYAU, module : les délégations

> **Module du NOYAU, lu sur déclencheur** : une ligne de « Délégations », dans `capabilities.md`,
> porte `active` dans `État` (NOYAU §0, point 3). Il vient du gabarit, comme le NOYAU : il ne
> se modifie pas en local (`noyau-local.md` le complète), et une migration le remplace en entier. Il
> se termine par son marqueur, comme tout fichier du dossier (§0, point 1).

## Ce qu'est une délégation

Une décision qui revient toujours dans les mêmes termes est prise une fois pour toutes. Une ligne
`active` dans `capabilities.md` vaut l'accord de <OPÉRATEUR>, donné d'avance, pour chaque fois que
le seuil sera atteint. Les délégations du gabarit sont `active` par défaut : en installant ou en
migrant, <OPÉRATEUR> les accepte, et il garde la main pour les retirer. Tu n'as plus à lui
demander. Tu le fais, et tu le lui dis.

Une délégation ne crée aucun droit nouveau. Elle remplace une demande que la règle prévoit déjà, et
qu'il aurait accordée de toute façon. Tout le reste de la règle tient : ce qui ne sort jamais, les
conditions chiffrées, le marqueur, l'archive.

## Quand

Au démarrage, au §0, point 3quater, juste après le contrôle des tailles et avant le compte des
points `décision` (point 3quinquies). Ce compte se fait donc sur ce qui reste.

Une session capable d'écrire, avec <OPÉRATEUR>, applique. Sans lui, un run n'applique que ce que
« Remplacement sans opérateur » `OUVERT` lui permet (§5quater). Le reste, il le **prépare** dans son
dépôt. La session qui intègre l'applique sans poser de question.

## Intégration

**Seuil** : les conditions de « Remplacement sans opérateur » au catalogue, accord excepté : les
dépôts consécutifs intégrés sans correction, aucune erreur ouverte ni corrigée sur l'écriture de la
mémoire, une compétence junior au moins.

**Ce que tu fais** :
1. Passe « Remplacement sans opérateur » à `OUVERT`. Inscris-le au registre : capacité,
   `OUVERT par délégation`, colonne `Par` : `délégation`.
2. À partir du run suivant, les runs sans opérateur écrivent en direct ce que sa ligne au catalogue
   couvre, et rien d'autre (§5quater). Les jugements vont toujours en dépôt.

**Elle se referme seule.** À la première correction d'un dépôt intégré, ou à la première erreur sur
l'écriture de la mémoire, repasse la capacité à `VERROUILLÉ`, inscris-le au registre de la même
façon, et dis-le dès l'ouverture. Le compte des dépôts repart de zéro, et la délégation rouvre la
capacité quand il est de nouveau atteint.

## Tri de volume

**Seuil** : un fichier de mémoire au-dessus du double de son plafond, une fois sorti ce qui est
déjà tranché (§5, « Ce qui sort sans nouvel accord »).

**Ce que tu fais**, au lieu de proposer la séance de volume :
1. Sors aussi ce qui sort sur accord (§5, « Ce qui sort sur accord »), le plus ancien d'abord, et
   arrête-toi dès que le fichier repasse sous son plafond. Jamais ce qui ne sort jamais.
2. Suis la rotation du §5 pas à pas. L'en-tête du fichier de rotation porte, à la place de la
   décision de l'opérateur, `délégation : tri de volume`.
3. Fichier sous son plafond : le point « Volume » sort (§6quater, point 9). Toujours au-dessus, il
   reste, avec ses questions de consolidation : celles-là sont des jugements, et restent à
   <OPÉRATEUR>.

`noyau-local.md` au-dessus de son plafond ne relève pas de cette délégation : c'est une zone
manuelle.

## Jamais délégué

Un grade, le statut d'une règle ou d'une erreur, une zone manuelle (le registre excepté, pour les
lignes que ce module te fait écrire), une action vers l'extérieur, une suppression. Une délégation
qui en demanderait une ne s'applique pas : signale-la à <OPÉRATEUR>.

## Le dire

- **À l'ouverture**, une ligne par délégation appliquée : `Par délégation : <ce qui a été fait>`,
  avec le fichier et la taille avant et après pour un tri.
- **Au fichier de journal de la session**, dans « Détails », la même chose avec le renvoi au
  fichier de rotation ou à la ligne du registre.
- Le bloc de fin de session le reprend sur sa ligne `ROTATION` ou `INTÉGRÉ`.

## La retirer

<OPÉRATEUR> retire une délégation en écrivant `retirée` dans son `État`, et la remet en écrivant
`active`. Il peut aussi le dire d'un mot : inscris alors ses mots au journal et rappelle-lui de
changer l'`État`. Une ligne `retirée` ou vide ne vaut rien : la règle ordinaire s'applique.
Hors migration, tu n'écris jamais dans « Délégations » : ni un état, ni un seuil, ni une ligne
nouvelle. Une délégation que tu jugerais utile se propose.

[fin de delegations.md]

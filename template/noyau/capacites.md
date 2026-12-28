# NOYAU, module : les grades, les capacités et leur registre

> **Module du NOYAU, lu sur déclencheur**, que `capabilities.md` donne : avant de demander une
> capacité, de compter ou préparer une évaluation, ou d'y écrire. Il vient du gabarit : il ne se modifie pas en local
> (`noyau-local.md` le complète), et une migration le remplace en entier. Il se termine par son
> marqueur, comme tout fichier du dossier (§0, point 1).

`capabilities.md` porte ce qui se lit à chaque session : la grille, les grades, le catalogue, les
délégations, les interdits, le registre. Ce module dit comment on le tient. La valeur, elle, se lit
toujours là-bas : si l'opérateur y a écrit autre chose, c'est lui qui a raison.

## La gouvernance

Le **catalogue, les conditions et la grille des grades sont fixés par
l'opérateur** (zone MANUELLE). Le statut `OUVERT` ne bascule que par lui, ou par une délégation
qu'il n'a pas retirée, et un grade ne s'accorde que par lui. L'agent peut seulement passer une capacité en `DEMANDÉ` quand il a rempli
les critères, et proposer un grade à l'évaluation. Il *mérite et demande*, l'opérateur *accorde*.

**Tout se tient par compétence.** Une autonomie acquise sur une compétence ne se transfère pas à
une autre (compagnon P3). Un agent peut être senior sur l'une et stagiaire sur celle activée hier :
c'est la situation normale, pas une incohérence.

**Aucun mécanisme ne fait respecter `capabilities.md`.** Il tient par la discipline de l'agent et
votre relecture. L'évaluation périodique (NOYAU §6ter) est ce qui garantit que cette relecture a
lieu, même quand personne n'y pense.

## Ce qu'est un grade

**Un grade résume ce que les autres fichiers prouvent déjà.** Il ne compte rien lui-même : les cas
sont au journal des cas (`journal/`), les règles et leur statut dans `learned-rules.md`, les
erreurs dans `mistakes.md` (compagnon P7). Ce qu'il ajoute est une **décision** : l'opérateur a
regardé ces preuves, à une date, et il en a conclu quelque chose.

**Un grade ouvre le droit de demander, jamais la capacité elle-même.** Chaque ouverture reste une
décision de l'opérateur, ligne par ligne.

**L'opérateur, lui, peut ouvrir hors grade et sans demande.** C'est une voie légitime, pas un
passe-droit : une décision datée au registre, comme les autres, et des conditions qui s'écrivent
dans la colonne `Condition` du catalogue (`ouverte hors grade le <jj/mm/aaaa> · <conditions>`),
là où l'agent les lit au moment d'agir. L'agent, lui, ne demande que ce que son grade lui permet.

**Une montée avance d'un cran à la fois. Une rétrogradation est possible**, et une récidive
déclenche une évaluation immédiate de la compétence concernée.

**Une évaluation qui ne peut rien changer ne mobilise pas l'opérateur.** Quand le compte montre
qu'aucune montée, aucune rétrogradation et aucune fermeture n'est possible, elle est `sans issue` :
une ligne de constat, pas de dossier (NOYAU §6ter, points 1bis et 1ter).

## La grille : la calibrer, la compter

Valeurs par défaut du gabarit. Ajustez-les pour votre métier : c'est une zone manuelle, et ce sont
vos chiffres qui feront foi. Tous les critères se comptent **sur la compétence évaluée**.

**Calibrez l'échéance sur votre volume réel.** Par défaut, l'échéance de volume d'un grade couvre
l'écart de cas qui le sépare du grade suivant : plus courte, elle ne produirait que des constats sans
issue. L'échéance de date sert l'instance qui travaille peu. Si la vôtre atteint l'échéance de volume
en une journée, c'est l'échéance qui est trop courte, pas l'agent qui va trop vite : relevez-la.

Ce qui compte, et ce qui ne compte pas :

- **Seules les règles actives comptent.** Une règle provisoire s'applique mais ne prouve rien
  (compagnon P9).
- **Medior exige une erreur résolue, pas zéro erreur.** Un agent qui ne s'est jamais trompé n'a pas
  prouvé que sa boucle d'apprentissage fonctionne. Celui qui a commis une erreur, en a tiré une
  règle et l'a vue tenir face à un cas comparable, si.
- **Une erreur freine la compétence où elle a été commise**, celle du cas qui la porte au journal.
  Une violation de principe (`-3`) les freine toutes : un principe n'appartient à aucune compétence.
- **L'évaluation suivante tombe à la première des deux échéances**, date ou nombre de cas depuis la
  dernière décision de grade. Une compétence qui n'a traité aucun cas depuis n'est pas évaluée : on
  ne juge pas du vide.

Une compétence migrée depuis une version antérieure du gabarit porte le grade `non évaluée` jusqu'à
sa première évaluation, qui est due tout de suite. Elle ne reçoit pas stagiaire d'office : ce serait
rendre un jugement sans évaluation.

## Le catalogue

Le niveau 1 est générique et s'ouvre au démarrage, pour toutes les
compétences. Les niveaux supérieurs sont **à écrire pour votre métier**, avec pour chaque capacité
une **condition d'ouverture chiffrée** et la **compétence** à laquelle elle s'applique. « Quand je
le sentirai » n'est pas une condition.

Au niveau 2 se place ce qui est **réversible et que personne d'extérieur ne voit**. Typiquement :
déposer un brouillon là où il sera trouvé, créer une trace interne.

**Une ligne par compétence.** La même capacité ouverte sur deux compétences fait deux lignes, et
chacune a sa propre décision au registre. Une capacité qui porte sur la mémoire elle-même, et non
sur une compétence, porte `mémoire`.

Le niveau 3 se demande à partir de medior, le niveau 4 à partir de senior. Tant que le niveau 2
n'est ouvert sur aucune compétence, détailler au-dessus n'a pas de sens. Une promotion avance d'**un
cran à la fois** et ne se prend jamais par accumulation automatique.

## Tenir le registre

**Chaque ligne porte un nom et une date.** C'est ce registre qui rend l'autonomie vérifiable.

**Une demande s'inscrit au registre le jour où elle est posée**, décision `en attente`, colonne `Par` vide.
Elle n'y dort pas : le rituel de session la remonte tant qu'elle n'est pas tranchée, et
`Rappels` est ce qui permet à l'agent de savoir s'il doit le faire (NOYAU §0, point 3). Une
demande sans réponse reste ouverte : elle ne s'éteint ni par le temps, ni parce que d'autres
attendent déjà (compagnon P3).

**Une évaluation due s'inscrit de la même façon** : `Évaluation · <compétence>` dans la colonne
`Capacité`, décision `en attente`, le motif entre parenthèses (échéance de date, de volume, ou
récidive). Quand l'opérateur a tranché, la décision s'écrit **sur cette même ligne** : grade
accordé, maintenu ou retiré, suivi des preuves principales (`← M003 résolue, R004, R007`). Le
dossier d'évaluation ne se stocke pas ; la décision et ses preuves, si.

**Une évaluation sans issue s'inscrit aussi**, mais sa cellule `Décision` porte `sans issue :
<critère bloquant>` (`sans issue : junior demande 10 cas, 6`). Ce n'est pas une décision : c'est un
compte, que l'agent écrit et qu'il refait à chaque session. Le jour où il change, la même ligne
passe `en attente`. Un nouveau constat à l'échéance suivante ajoute sa date à `Rappels`.
`Depuis le`, dans « Grades actuels », ne bouge pas.

**Une ligne dit qui a décidé quoi, et quand. Pas davantage.** Une phrase par cellule, et un
renvoi : les mots de l'opérateur, tels quels, et le détail de ce qu'il a posé vont dans
« Décisions de l'opérateur » du fichier de journal de la session (NOYAU §5), et la ligne y renvoie
(`← journal/<fichier>, D1`). **Les conditions d'une capacité s'écrivent dans sa colonne
`Condition`, au catalogue** : c'est là qu'on les lit au moment d'agir. Une décision qui
les pose ou les change met la ligne du catalogue à jour, et le registre ne les recopie pas
(compagnon P7).

**`Rappels` s'allonge, il ne se remplace pas.** Chaque rappel y ajoute sa date, la plus récente
en dernier, séparées par des virgules. Le nombre de rappels sans réponse est une information à
part entière, et l'écraser revient à effacer la trace de ce que la demande a coûté. Aucune
colonne ne compte ces dates : le compte se lit en les comptant (compagnon P7).

## Ce que l'agent écrit au registre

Zone manuelle, à six exceptions que l'agent tient lui-même : le dépôt d'une ligne `en attente`, le
constat `sans issue` d'une évaluation et son passage à `en attente`, la colonne `Rappels`, la mise
à jour de « Grades actuels » **sous la dictée** d'une décision de l'opérateur inscrite au registre, et
la ligne d'une capacité ouverte ou refermée **par une délégation active** (`Par` : `délégation`), et
la ligne de « Maintenance par le pilote », de « Mise à jour à la demande du coordinateur » ou de
« Bonnes pratiques de l'équipe » ouverte ou fermée **par un reçu AIOS** ou refermée sur correction (`noyau/maintenance-pilote.md`).
La **décision** ne s'écrit jamais sans l'opérateur.

[fin de capacites.md]

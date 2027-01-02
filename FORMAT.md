# FORMAT.md : ce que l'écran a le droit de lire

> **À lire avant de modifier un fichier de `template/`.** Ce document liste la part du format des
> fichiers de mémoire que l'écran de lecture interprète. Cette part est **contractuelle** : la
> changer casse l'écran de toutes les instances posées. Tout ce qui n'est pas listé ici est libre,
> et le restera.
>
> L'écran est un accessoire de lecture, pas un organe : une instance sans écran fonctionne à
> l'identique. Ce contrat n'existe donc pas pour contraindre la mémoire, il existe pour que
> l'accessoire ne devienne jamais une raison de ne pas faire évoluer le gabarit.

Version du contrat : **10**, introduite avec compagnon 0.60.0 (`choix-courants.md`, section 7ter). La version 9 (0.57.0) a apporté `modele.md` (section 5ter). La version 8 (0.54.0) a apporté les champs à forme fixe (sections 5bis et 7bis). Les versions 1 (0.13.0), 2 (0.14.0),
3 (0.15.0), 4 (0.17.0), 5 (0.19.0), 6 (0.28.1), 7 (0.38.0), 8 et 9 restent lues sans erreur : tout ce que les suivantes ajoutent est facultatif, et un fichier qui ne
le porte pas s'affiche comme avant.

---

## 1. Le principe

L'écran ne reçoit aucune interprétation. Il reçoit les fichiers de mémoire recopiés entiers et
verbatim dans `_ecran/etat.js`, et il les lit lui-même, dans le navigateur.

Trois conséquences, qui sont le cœur du dispositif :

1. **L'agent n'a aucun pouvoir d'omission.** Il ne choisit pas ce qui est affiché, il copie des
   fichiers nommés dans une liste fixe. Ce qu'il transporte, il le transporte en entier.
2. **Ce qui est affiché est vérifiable sur place.** Chaque section porte un bouton qui ouvre le
   texte brut du fichier dont elle est tirée. En cas d'écart entre l'écran et le fichier, c'est le
   fichier qui a raison, et l'écran le dit.
3. **Ce qui n'est pas lisible se déclare.** Un fichier non transporté s'affiche comme non
   transporté. Un fichier transporté mais dont rien n'a pu être lu s'affiche comme non lisible,
   avec un renvoi à sa source. L'écran n'invente jamais, et ne laisse jamais un blanc sans motif.

## 2. Ce que le dépôt livre

`ecran/compagnon.html` est l'écran lui-même. Il se copie **à la racine de l'instance**, à côté de
`ai-memory/`, et se remplace en migrant comme n'importe quel fichier du gabarit.

`ecran/etat.js` est un **état d'exemple**, celui d'une instance fictive. Il n'est pas copié dans une
instance : il sert à ouvrir l'écran depuis le dépôt et à voir ce qu'il donne, sans rien installer.
L'écran cherche son état à deux endroits, `_ecran/etat.js` d'abord puis `etat.js` à côté de lui, ce
qui fait fonctionner les deux cas avec un seul fichier.

Une instance ne reçoit donc aucun fichier d'amorçage. Tant que l'agent n'a pas régénéré son état,
l'écran affiche qu'il n'en a pas et pourquoi : c'est un état normal, et la page le dit pour que
personne n'y voie une panne.

## 3. Ce qui est transporté

| Fichier | Transporté | Pourquoi |
|---|---|---|
| `learned-rules.md` | oui | règles, hypothèses, contradictions |
| `mistakes.md` | oui | erreurs et frein de l'autonomie |
| `capabilities.md` | oui | grades, niveaux, interdits, registre |
| `operational-state.md` | oui | niveau courant, points chauds, et le journal des instances d'avant 0.17.0 |
| `journal/*.md` (contrat 4) | oui, **tous**, sous la clé `journal/<nom>` | le journal des cas, un fichier par session |
| `principles.md` | oui | socle, court |
| `objectives.md` | oui | compétences visées |
| `VERSION.md` | oui | version du gabarit et écarts |
| `report.md` | oui, s'il existe | rapport de sortie, facultatif |
| `equipe.md` | **non** | lu par le coordinateur seul ; l'écran ne l'affiche pas (0.22.0). La vue de coordination le reçoit par `equipe.js` (section 12, 0.38.0) |
| `paire.md` | **non** | réglage de la paire, zone manuelle ; l'écran ne l'affiche pas (0.32.0) |
| `NOYAU-instructions-projet.md` | **non** | volumineux, et le plus spécifique du métier |
| `noyau-local.md` | **non** | même raison que le NOYAU, dont il est la suite |
| `procedures.md` | **non** | chemins, comptes, parfois des identifiants |
| `hotes/*.md` | **non** | outils et chemins du poste ; rien que l'écran affiche (0.24.0) |
| `examples.md` | **non** | non affiché |
| `repliques.md` | **non** | décoratif ; AIOS le lit directement pour la bulle du salon (0.52.0) |
| `modele.md` | **non** | réglage de lancement ; AIOS le lit et l'écrit directement (0.57.0) |
| `choix-courants.md` | **non** | AIOS le lit directement pour « Réglé sans vous » (0.60.0) |
| `bonnes-pratiques.md` | **non** | chez le pilote seul ; AIOS le lit directement pour la salle de réunion du Plateau (0.53.0) |
| `reunion/**` | **non** | propositions et résumés de la réunion d'équipe ; AIOS lit le résumé (0.53.0) |
| `_archive/**` (dont les fichiers de rotation, 0.27.0) | **non** | l'écran montre ce que l'agent lit à chaque session, pas l'historique |

Le motif du tri n'est pas le poids : `etat.js` complet reste indolore. Le motif est l'exposition.
`etat.js` est conçu pour être autoportant, donc c'est le fichier qui part par mail sans qu'on y
pense. Autant qu'il ne contienne ni le NOYAU ni les procédures.

L'écran affiche en pied de page ce qu'il a reçu et ce qu'il n'a pas reçu, pour qu'une absence se
voie au lieu de disparaître en silence.

**Depuis la 0.27.0, ce qui a fait l'objet d'une rotation n'est plus transporté** : il est dans
`_archive/`, et la section « Rotations » de chaque fichier dit où. Une règle archivée, le dossier
d'une erreur corrigée, une vieille progression ne s'affichent donc plus. C'est voulu : l'écran
montre la lecture de run, celle sur laquelle l'agent décide. Rien de ce qui freine ou attend ne
sort par une rotation (NOYAU §5), donc rien de ce que l'écran existe pour montrer.

### Le témoin d'attente (contrat 3)

`_ecran/attente.js`, à côté de `etat.js`, est **facultatif** et tient en une ligne :
`window.COMPAGNON_ATTENTE = { depuis: "<AAAA-MM-JJ HH:MM>" };`, ou `= null;`. Un run qui n'a pas pu
régénérer l'état le crée s'il n'existe pas (NOYAU §5quater) ; la session qui intègre le remet à
`null`. S'il porte une date, l'écran affiche en tête qu'il n'est pas à jour, depuis quand, et où
attendent les mises à jour. Absent, nul ou illisible : l'écran n'affiche rien de plus. Ce fichier
existe parce qu'un hôte en création seule ne peut pas réécrire `etat.js` : sans lui, un écran périmé
aurait l'air à jour, exactement ce que le §5ter veut empêcher.

## 4. Règle d'échappement de `etat.js`

Le contenu voyage dans des gabarits de chaîne. Dans chaque fichier recopié, l'agent échappe, dans
cet ordre : la barre oblique inverse, l'accent grave, puis la séquence dollar-accolade. Rien
d'autre n'est modifié : ni l'indentation, ni les accents, ni les emoji, ni les sauts de ligne.

## 5. Les blocs « Clé : valeur »

Utilisés par `learned-rules.md` et `mistakes.md`.

Une clé n'est reconnue que **en début de ligne**, indentation autorisée, **ou juste après un point
médian** `·`. Partout ailleurs, deux points au milieu d'une phrase restent de la ponctuation.

La valeur court jusqu'à la clé suivante, ce qui permet les valeurs sur plusieurs lignes, recollées
en un paragraphe, et plusieurs clés sur une même ligne séparées par `·`.

> **La seule chose à ne pas faire** : commencer une ligne de valeur par le nom d'une autre clé
> connue. La valeur serait coupée là. En pratique, indenter les continuations suffit à l'éviter,
> puisqu'une clé indentée reste une clé : c'est le mot lui-même qui est réservé, pas sa position.

### Clés d'une règle

`Domaine`, `Contexte`, `Règle`, `Origine`, `Statut`, `Score cumul`, `Score récent`, `Confiance`,
`Occurrences`, `Dernière conf`. Le titre du bloc est `## R### : <titre>`.

### Clés d'une erreur

`Fait`, `Pourquoi faux`, `Cause racine`, `Ce que je n'ai PAS fait, et qui aurait suffi`,
`Règle générée`, `Sévérité`, `Catégorie`, `Famille`, `Statut`, `Récidive`, `Date`. Le titre du bloc est
`## M### : <titre>`.

Depuis la 0.27.0, une erreur `corrigée` peut n'avoir plus que sa **fiche** : `Pourquoi faux` et `Ce
que je n'ai PAS fait` sont sortis par rotation, et `Fait` porte `dossier complet dans <chemin>`. Une
clé absente ne s'affiche pas ; aucune clé nouvelle n'est introduite, le contrat ne change pas.

## 5bis. Les champs à forme fixe (contrat 8)

Depuis la 0.54.0, deux champs que le code lit ne vivent plus dans un tableau, mais sur des lignes
`Clé : valeur` au sens de la section 5. **La forme est fixe** : la clé en début de ligne, sans puce,
sans gras, sans retrait ; puis ` : ` et la valeur. On change une valeur, jamais une clé.

- **`VERSION.md`, l'en-tête** : une clé par ligne, `Gabarit`, `Version courante`, `Dépôt de
  référence`, `Copie locale`, `Instance`, `Posée le`, `Alignée sur`, `Écran`. `Version courante`
  porte le numéro seul, `x.y.z`.
- **`capabilities.md`, « Grades actuels »** : une ligne par compétence,
  `Compétence : <identifiant : nom> · Grade : <grade> · Depuis le : <jj/mm/aaaa> · Accordé par : <qui>`.
  Ces quatre clés, dans cet ordre, séparées par ` · `. `Grade` porte un mot du vocabulaire de la
  section 6, en clair.

**Le repli.** Une instance d'avant la 0.54.0 garde ses tableaux : l'écran et AIOS les lisent encore,
tant qu'aucune ligne de la nouvelle forme n'existe dans la section.

**Le contrôle.** À partir de la 0.54.0, le Docteur d'AIOS signale en « À régler » (« Champ lu par
AIOS hors de sa forme fixe ») tout écart à cette section, à la section 7bis et aux vocabulaires
figés de la section 6 : une clé absente ou renommée, un grade hors vocabulaire, une date mal
formée, un tableau resté à la place des lignes. Une dérive se voit au prochain passage, pas le jour
où une décision disparaît de l'écran.

## 5ter. Le modèle de l'agent (contrat 9)

`modele.md`, **facultatif**, porte une ligne `Clé : valeur` par IA, à la forme fixe de la section
5bis : `Claude`, `Codex`, `Gemini`. La valeur est `automatique`, ou le nom d'un modèle tel que cette
IA l'accepte au lancement : 80 caractères au plus, lettres, chiffres et `. _ : @ / [ ] -`, le premier
étant une lettre ou un chiffre. Aucun espace, aucune autre ponctuation.

**Tout ce qui n'est pas lisible vaut `automatique`** : fichier absent, clé absente, clé répétée,
valeur hors de cette forme. Le nom d'un modèle n'est jamais passé à un programme sans ce contrôle.

**Le retour en automatique.** Quand une IA refuse le modèle, AIOS remet sa ligne à `automatique` et
pose, ou remplace, une seule ligne de trace, dont les trois clés sont figées :
`Remis en automatique : <IA> · Modèle : <nom refusé> · Le : <jj/mm/aaaa>`. Le choix suivant pour
cette IA retire la trace.

C'est, avec les reçus de `decisions-operateur-aios/`, le seul fichier de `ai-memory/` qu'AIOS écrit.
Il ne touche qu'à ces lignes : le reste du texte est rendu tel quel. Le gabarit ne nomme aucun modèle,
parce que leur liste change plus vite que lui.

## 6. Les vocabulaires figés

Ce sont les seuls mots dont l'écran change le sens de ce qu'il affiche.

| Champ | Valeurs | Lecture |
|---|---|---|
| Statut d'une règle | `hypothèse`, `provisoire`, `active`, `en-consolidation`, `archivé` | premier mot du champ, gras ou non ; ce qui suit entre parenthèses est libre |
| Statut d'une erreur | `ouverte`, `corrigée`, `résolue` | idem |
| Famille d'une erreur | `conception`, `vérification`, `désalignement`, `non classée` | premier mot du champ ; depuis la 0.45.0, absente des erreurs plus anciennes |
| Date d'un statut | la mention `depuis le <jj/mm/aaaa>` accolée au statut | l'écran en tire l'ancienneté, mesurée par rapport à `arrete_le` et non par rapport à maintenant : il décrit un moment figé |
| Statut d'une capacité | le mot `OUVERT`, `DEMANDÉ`, `VERROUILLÉ` ou `SUR ACCORD` | lu sur le mot, pas sur l'emoji. Depuis la 0.27.0, le gabarit n'en porte plus aucun (NOYAU §5, « Aucun emoji ») ; une instance plus ancienne qui en a encore s'affiche à l'identique |
| Décision au registre | la mention `en attente` ; depuis le contrat 5, une cellule qui commence par `sans issue` | `sans issue` : l'évaluation est inscrite mais n'attend aucune décision ; elle ne compte pas dans « Évaluations dues » et n'est pas signalée comme non inscrite. Tout autre texte est affiché tel quel |
| Évaluation au registre | la cellule `Capacité` commence par `Évaluation`, suivie de l'identifiant de la compétence | la ligne va dans la file « Évaluations dues » au lieu de « Capacités demandées » |
| Grade | `stagiaire`, `junior`, `medior`, `senior`, `expert`, ou `non évaluée` | premier mot de la cellule, gras ou non ; le grade est relié à la grille par ce mot |
| Cadence d'un grade | « `<n>` jours, semaines, mois ou ans » et « `<n>` cas », dans n'importe quel ordre | l'écran calcule la prochaine échéance ; une partie absente ne déclenche rien |
| État d'une contradiction | la mention `Ouverte` | |
| Type d'un point chaud | `décision` ou `attente` (0.28.0, lu depuis le contrat 6) | premier mot de la cellule. Seules les `décision` comptent dans la file « décisions à prendre » ; les `attente` s'affichent à part, sans compter. Un tableau sans cette colonne, une cellule vide ou un mot inconnu : le point compte comme une décision, comme avant. La colonne `Depuis` donne l'ancienneté, mesurée par rapport à `arrete_le` ; au-delà de trente jours, une décision est marquée « revue due » (NOYAU §6quater) |

**Le cas le plus important du contrat : la confiance.** Le champ a deux formes, et deux seulement.

- `**non établie** (N occurrences sur M)` : l'écran affiche N points sur M et les mots « non
  établie ». Il n'affiche **jamais** de pourcentage, parce qu'une confiance non établie n'est pas
  une confiance basse. Sous trois occurrences, il n'y a rien à mesurer.
- un nombre décimal, virgule ou point : affiché tel quel.

Toute autre forme est affichée en clair sans être interprétée.

**La date du statut est facultative.** Une entrée écrite avant la convention, donc sans la mention
`depuis le`, reste parfaitement lisible : l'écran n'affiche simplement pas d'ancienneté. Aucune
migration de contenu n'est nécessaire, et aucune date ne doit être inventée pour faire propre.

L'écran n'assortit cette ancienneté d'aucun seuil ni d'aucune alerte. Le gabarit ne définit pas ce
qu'est une règle qui traîne, donc l'écran affiche le nombre et laisse le jugement à qui lit.

## 7. Les tableaux

L'écran lit les tableaux **par position de colonne**, pas par intitulé. Les intitulés peuvent donc
être réécrits librement ; l'ordre des colonnes, non.

| Où | Colonnes, dans l'ordre |
|---|---|
| `capabilities.md`, la grille | grade, pour y accéder, permet de demander, évaluation suivante |
| `capabilities.md`, grades actuels (avant 0.54.0 ; ensuite, section 5bis) | compétence, grade, depuis le, accordé par |
| `capabilities.md`, un niveau | capacité, ce que ça permet, condition, statut, compétence (facultative) |
| `capabilities.md`, registre | date, capacité, décision, par, rappels (plusieurs dates séparées par des virgules) |
| `learned-rules.md`, hypothèses | id, hypothèse, origine, occurrences |
| `learned-rules.md`, contradictions | id, objet, état |
| `operational-state.md`, points chauds | numéro, sujet, attente, type (facultative, 0.28.0), depuis (facultative, 0.28.0), recommandation (facultative, 0.42.0) |
| `operational-state.md` (avant 0.17.0) et chaque `journal/*.md`, journal des cas | numéro, date, sujet, corrections, trace, compétence |
| `VERSION.md`, écarts | référence, écart, raison |
| `VERSION.md`, historique | date, de vers, ce qui a été fait |
| `report.md`, fait | numéro, objet, référence, vérifié par, validé par |
| `report.md`, à faire | numéro, objet, référence, échéance, si repoussé, validé par |
| `report.md`, en attente | numéro, sujet, ce qui manque, recommandation (facultative, 0.28.0) |

**Les lignes d'exemple du gabarit sont ignorées.** Une ligne est tenue pour un exemple dès qu'**une
seule** de ses cellules est un emplacement à remplir, c'est-à-dire du texte entièrement entouré de
chevrons, avec ou sans accents graves autour, ou un libellé commençant par `_ex`. Une vraie donnée
n'a jamais cette forme.

Le critère porte sur toutes les cellules et non sur la première, parce que la première est souvent
une date ou un numéro d'exemple qui, elle, ressemble à une vraie valeur. Sans cela, une instance
fraîchement posée afficherait une demande de capacité en attente qui n'existe pas et une
contradiction ouverte qu'elle n'a jamais eue, toutes deux venues du gabarit vierge.

## 7bis. Les intitulés figés (contrat 8)

L'écran lit les tableaux par position ; **AIOS les lit par le nom de leurs colonnes**. Pour qu'un
tableau reste lisible par les deux, ses premières colonnes portent, depuis la 0.54.0, des
intitulés figés, dans cet ordre. Une colonne en plus vient après. Un bandeau au-dessus de chaque
tableau le rappelle.

| Où | Premières colonnes, intitulés exacts |
|---|---|
| `operational-state.md`, points chauds | `#`, `Sujet`, `Attente`, `Type`, `Depuis`, `Recommandation` |
| `report.md`, en attente d'une décision | `#`, `Sujet`, `Ce qui manque pour trancher`, `Recommandation` |
| `capabilities.md`, registre | `Date`, `Capacité`, `Décision`, `Par`, `Rappels` |
| `capabilities.md`, délégations | `Délégation`, `Seuil`, `Ce que l'agent fait seul`, `État`, `Où en est` |
| `equipe.md`, les membres | `Membre`, `Projet`, `Rapport`, `Tâche programmée`, `Passage attendu`, `Relançable`, `Décisions`, `Consignes`, `Ce qu'il m'adresse`, `Depuis le` |
| `paire.md`, mes paires | `Collègue`, `Son projet`, `Ce qu'il m'adresse`, `Mon rôle`, `Chantier`, `Relais`, `Depuis le` |

Et des valeurs exactes, contrôlées par le Docteur : `Type` d'un point chaud vaut `décision` ou
`attente` ; une demande non tranchée porte exactement `en attente` dans `Décision`, sans rien
autour ; `Relançable`, `Décisions` et `Consignes` valent `oui` ou `non` ; `Mon rôle` vaut `pilote`
ou `exécutant` ; chaque erreur de `mistakes.md` porte une seule ligne `Statut :` dont le premier
mot est `ouverte`, `corrigée` ou `résolue`.

## 7ter. Les choix réglés sans l'opérateur (contrat 10)

`choix-courants.md`, **facultatif**, porte sous le titre `Choix réglés` un tableau aux intitulés
figés, dans cet ordre : `#`, `Date`, `Choix`, `Ce qui a été fait`, `Pour revenir en arrière`, `Par`,
`État`. `Date` est au format `jj/mm/aaaa`. `État` commence par `appliqué` ou `annulé` ; tout autre
premier mot s'affiche tel quel, sans bouton pour annuler.

AIOS le lit et ne l'écrit jamais. Son bouton « Annuler » porte la demande à l'agent, dans son
terminal : c'est l'agent qui revient en arrière et qui change l'`État`. Fichier absent : rien ne
s'affiche, et ce n'est pas un défaut.

## 8. Les titres de section

Repérés par **mot contenu**, pas par égalité stricte, ce qui laisse la formulation libre. Les mots
réservés : `Identité`, `Entretien`, `Points chauds`, `Journal des cas`, `Motifs ouverts`,
`Hypothèses`, `Contradictions`, `Interdits`, `Registre`, `Écarts`, `Historique`, `En un
paragraphe`, `Fait`, `À faire`, `En attente d'une décision`, `Retour d'expérience` (0.53.0), `Non couvert`, et
`Niveau <n> : <titre>`, et depuis la version 2 du contrat `La grille` (en début de titre) et
`Grades actuels`. La section `Rotations` (0.27.0) ne porte aucun de ces mots, et l'écran ne la lit
pas.

## 8bis. Les compétences

Une compétence se reconnaît à **son premier mot**, jusqu'à l'espace, aux deux-points ou au point
médian : `C01 : revue de presse` et `C01` désignent la même. C'est ce premier mot qui relie « Grades
actuels », la colonne `Compétence` du journal des cas, celle des capacités et les lignes
`Évaluation · C01` du registre. La casse est indifférente.

**Ce que l'écran calcule, et ce qu'il ne décide pas.** Pour chaque compétence, il compte les cas du
journal postérieurs à `Depuis le` et ajoute la durée de la grille à cette date. Il en tire la
prochaine échéance, et il signale une évaluation que la grille dit due mais que le registre ne porte
pas. Une ligne `sans issue` compte comme portée (contrat 5) : l'écran la montre en veille, avec son
critère bloquant, et ne refait pas le test du NOYAU §6ter, qui demande de juger ce qu'un critère
compte. Il ne déclare jamais une évaluation faite, ni un grade changé : seul le registre le fait.
Depuis le contrat 4, les cas sont lus dans tous les fichiers `journal/` transportés, en plus de ceux
qu'`operational-state.md` porterait encore ; un même numéro n'est compté qu'une fois. Les
rectifications ne sont pas appliquées par l'écran. Quand le journal a été archivé en partie, ou
qu'une rectification change un cas, le compte peut différer ; les fichiers font foi.

## 9. Les identifiants

`R###` pour une règle, `M###` pour une erreur, `P###` pour un principe dur, `H-##` pour une
hypothèse, `C-##` pour une contradiction. Les deux premiers servent de titre de bloc, les autres
de première cellule de tableau.

## 10. Le front-matter du rapport

`report.md` s'ouvre sur un bloc entre deux lignes de trois tirets, en clés simples et listes à
puces indentées. Clés lues : `run`, `statut`, `arrêté_le`, `périmé_après`, `compétence`,
`autonomie`, `couvert`, `non_couvert`.

Depuis la 0.22.0, l'en-tête porte des clés de relevé : `gabarit`, `relancé_par`,
`demandes_en_attente`, `évaluations_dues`, et `coordonné_par` depuis la 0.22.1 ; `statut` peut
valoir `jamais tourné`, et `repli` depuis la 0.23.0. L'écran ne les
interprète pas : elles servent au coordinateur (NOYAU §5septies). Une valeur peut contenir deux-points
(`relancé_par` porte une heure) : seul le premier sépare la clé de la valeur.

## 11. Ce que la construction de l'écran a révélé

Un écran qui lit vraiment les fichiers découvre ce que les fichiers ne disent pas. C'est son
deuxième usage, et il est écrit ici pour que les prochains relevés s'y ajoutent.

Trois manques relevés le 15/09/2026, en construisant la première version. Les trois sont corrigés
dans la 0.13.0 :

- une règle ne portait pas la date de son statut, donc rien ne distinguait une règle qui mûrit
  d'une règle qui stagne ;
- une erreur ne portait que la date de l'incident, alors que la rotation vers `_archive/` repose
  sur « résolue depuis longtemps » ;
- la colonne `Rappelé le` ne disait pas si elle gardait un rappel ou tous, alors que le nombre de
  rappels sans réponse est ce qui mesure l'attente.

Aucun n'était un défaut de l'écran. Tous étaient des endroits où le gabarit prévoyait une décision
fondée sur la durée, sans écrire la durée.

Trois constats relevés le 25/10/2026, en construisant la vue de coordination sur une équipe réelle
de quatorze agents. Aucun n'est corrigé dans la 0.38.0 : ils sont écrits pour qu'une version
suivante décide.

- **Les heures des rapports ne parlent pas toutes le même fuseau.** Un run cloud écrit
  `12:03 UTC`, une session sur le poste écrit l'heure locale sans le dire. La vue lit le suffixe
  `UTC` quand il est là ; sans lui, une heure ambiguë est prise pour locale.
- **La clé `gabarit` d'un rapport date du rapport.** Un membre migré depuis son dernier run reste
  affiché en retard jusqu'au run suivant. C'est exact au sens du rapport, et trompeur au sens du
  parc.
- **Un membre sans rapport ne se voit que par son absence.** Ni sa version, ni ses décisions en
  attente n'atteignent la vue tant qu'il n'écrit pas `report.md`.

## 12. La vue de coordination (contrat 7)

`ecran/coordination.html` est la vue d'une **équipe**. Elle ne se pose que chez un coordinateur, à
côté de `compagnon.html`, et se remplace en migrant. Elle cherche son état à `_ecran/equipe.js`
d'abord, puis à `equipe.js` à côté d'elle : le dépôt livre un `ecran/equipe.js` d'exemple, une équipe
fictive, qui n'est pas copié dans une instance.

`equipe.js` définit `window.COMPAGNON_EQUIPE`, avec ces clés :

| Clé | Contenu |
|---|---|
| `schema` | `compagnon/equipe/1` |
| `gabarit` | la version du coordinateur, celle de son `VERSION.md` |
| `derniere_etiquette` | la dernière étiquette du dépôt relevée pendant ce passage, ou vide |
| `coordinateur`, `operateur` | les noms, tels que le NOYAU les porte |
| `arrete_le` | l'heure réelle du passage, `AAAA-MM-JJ HH:MM` |
| `equipe` | `equipe.md`, entier, verbatim |
| `rapport_coordinateur` | le `report.md` du coordinateur, entier, verbatim |
| `membres` | une entrée par ligne de `equipe.md`, dans son ordre : `nom`, `lecture` (`lu`, `absent`, `illisible`, `non lu`), `motif` quand ce n'est pas `lu`, et `rapport`, entier, verbatim, quand c'est `lu` |

La règle d'échappement est celle de la section 4. Ce qui est transporté d'un membre se limite à son
`report.md` : sa mémoire n'y entre jamais, ni son dossier d'échange (compagnon P12).

Ce que la vue lit dans ces textes, et qui devient donc contractuel :

- dans `equipe.md`, le tableau de la section « Les membres », par nom de colonne : `Membre`,
  `Projet` (jusqu'à la première virgule), `Tâche programmée` (la mention `lecture seule`),
  `Relançable` et `Décisions` (`oui` en tête de cellule). La colonne `Consignes` n'est pas lue ;
- dans chaque rapport, le front-matter de la section 10, et les clés `statut`, `arrêté_le`,
  `périmé_après`, `gabarit`, `non_couvert`, `demandes_en_attente`, `évaluations_dues`. Une heure
  suivie de `UTC` est lue en UTC, toute autre en heure locale ;
- les sections « En un paragraphe », « À faire » et « En attente d'une décision », par le début de
  leur titre, et leurs tableaux par nom de colonne : `Sujet`, `Ce qui manque`, `Recommandation` ;
  `Objet`, `Référence`, `Échéance`, `Si c'est repoussé` ;
- dans `Ce qui manque`, la mention « posé en `D<NN>` » (`noyau/en-paire.md`, point 4).

**La vue n'écrit rien.** Une décision porte une case « ok » quand trois conditions tiennent : le
membre a `Décisions` à `oui`, le point est posé dans une mission `D`, et il a une recommandation.
Sinon, la case laisse la raison. Les cases cochées donnent un texte, une ligne par point,
`<membre> · D<NN> · <sujet> : ok`, que l'opérateur colle dans la conversation du coordinateur.
C'est là qu'il devient sa décision (`noyau/en-paire.md`, points 6 et 7). Rien n'est mémorisé
d'une ouverture à l'autre.

Le reste est calculé dans le navigateur, et ne s'écrit nulle part : un rapport est périmé quand
`arrete_le` dépasse son `périmé_après` ; une échéance est dépassée quand elle précède `arrete_le` ;
un membre est en retard quand son `gabarit` est inférieur à `derniere_etiquette`, ou à défaut à la
version du coordinateur ; un rapport encore plein de trous entre chevrons se lit `jamais tourné`.

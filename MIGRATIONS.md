# compagnon : Migrations

Comment une instance déjà en service rattrape une nouvelle version du gabarit.

## Le principe

Une instance mélange deux choses : la **structure** qui vient du gabarit (schémas d'entrée, seuils de
maturation, rituel de session, gouvernance des zones manuelles) et le **contenu** qui appartient à
l'opérateur (ses règles, ses erreurs, ses cas, son état).

Une migration touche la structure et **ne touche jamais au contenu**. Elle ne se fait donc pas par
écrasement de fichiers : elle se fait en appliquant, un par un, les changements décrits ci-dessous.

C'est l'agent qui l'applique, en lisant ce document. **Il n'y a pas de script, et il n'y en aura
jamais** : c'est compagnon P11. Un procédé qui transforme une mémoire sans l'avoir lue et sans pouvoir dire ce
qu'il a changé n'est pas une migration, c'est une réécriture.

## Comment une instance connaît sa version

Chaque instance porte un fichier `ai-memory/VERSION.md` qui déclare la version du gabarit dont elle
est née, et l'historique de ses migrations. Une instance sans ce fichier est antérieure à la 0.3.0 :
traitez-la comme une **0.2.0** et appliquez tout ce qui suit.

## Se mettre à jour

Trois routes, par ordre de préférence. Une seule suffit.

| Route | Pour quel hôte | Ce qu'elle donne |
|---|---|---|
| **Le dépôt cloné** | Un hôte avec un shell : Claude Code, Cowork, un terminal | Le texte à l'étiquette, plus le commit exact, donc un rapport vérifiable |
| **Le web** | Un hôte qui sait lire une URL, un projet de chat par exemple | Le même texte, à la même étiquette, sans rien installer |
| **L'opérateur colle** | Un hôte qui n'a ni shell ni accès web | Le texte, sans traçabilité automatique |

La plupart des instances n'auront jamais de clone : la route web est la voie normale, la première
est celle de qui développe le gabarit.

### Où vit le clone

Le dépôt se clone **à côté** de l'instance, jamais dedans :

```
Projects/
  compagnon/          <- le clone du gabarit
  <votre projet>/
    ai-memory/        <- votre mémoire, elle n'est dans aucun dépôt
```

C'est cette séparation, et rien d'autre, qui rend un `git fetch` inoffensif : `ai-memory/` n'est
versioné par aucun dépôt, donc aucune opération git sur le clone ne peut atteindre votre contenu.
Un clone posé à l'intérieur du projet supprime cette garantie. La première mise à jour devient
capable d'écraser une mémoire, et on retombe exactement sur ce que compagnon P11 interdit.

### S'aligner sur une étiquette, pas sur `main`

`main` est l'atelier. Il porte le travail en cours, parfois non commité, qui ne correspond à aucune
version publiée. Une instance s'aligne toujours sur une **étiquette**, seule chose dont on puisse
dire à la fois le numéro et le contenu.

```
git fetch --tags
git tag -l                          # la liste des versions publiées
git show v0.5.6:MIGRATIONS.md       # le texte exact de cette version
```

`git show` lit un fichier à une étiquette **sans déplacer le clone** : pas de `checkout`, pas de
`HEAD` détaché à rattraper la fois suivante, et le clone reste utilisable pour la mise à jour
d'après. Le rapport de migration cite alors l'étiquette et le commit, ce qui le rend vérifiable par
quelqu'un d'autre que celui qui l'a écrit.

### Sans dépôt local : la route web

Le dépôt est public. N'importe quel hôte capable de lire une URL peut donc lire le même texte, à la
même étiquette, sans rien cloner ni installer. Aucune authentification.

**1. Trouver la dernière version publiée.**

```
https://api.github.com/repos/webdigit/compagnon/tags
```

La première entrée porte l'étiquette la plus récente. Deux replis si cette adresse est inaccessible :
la page `https://github.com/webdigit/compagnon/tags`, ou le premier titre `## [x.y.z]` de
`https://raw.githubusercontent.com/webdigit/compagnon/main/CHANGELOG.md`.

Ce dernier repli lit `main`, ce que la section précédente interdit. La nuance tient en une phrase :
on y prend un **numéro**, jamais un contenu. Et si l'étiquette annoncée par le changelog ne répond
pas à l'étape 2, c'est qu'elle n'est pas publiée : prenez la précédente.

**2. Lire le guide à cette étiquette.**

```
https://raw.githubusercontent.com/webdigit/compagnon/refs/tags/<étiquette>/MIGRATIONS.md
```

C'est ce fichier-ci, au mot près, tel qu'il était à la publication de cette version.

**3. Récupérer un fichier du gabarit, si la migration en demande un.**

```
https://raw.githubusercontent.com/webdigit/compagnon/refs/tags/<étiquette>/template/<fichier>.md
```

Rien d'autre ne passe par cette route. En particulier, **aucune écriture ne vient du web** : l'agent
lit un texte, décide, applique lui-même et rend compte. C'est compagnon P11, et la provenance du texte n'y
change rien.

### Ce que l'hôte doit fournir

Une des trois routes, pas davantage. Ce que l'agent ne fait **jamais**, c'est prétendre avoir
récupéré une version. S'il n'a pas pu lire le `MIGRATIONS.md` de la version visée, il le dit et
demande qu'on le lui fournisse. Une migration appliquée de mémoire n'est pas une migration.

### La procédure

Dites à votre agent, en session :

> « Mets-toi à jour par rapport au gabarit compagnon. »

Ce qu'il doit faire, dans cet ordre :

0. **Si l'instance n'a pas encore de `noyau-local.md`, faire d'abord l'extraction** décrite dans
   la migration 0.15.0 → 0.15.1, **avant toute autre migration**, même plus ancienne. C'est la
   seule exception à l'ordre : les migrations qui précèdent remplacent des sections du NOYAU, et
   elles écraseraient ce qui n'en a pas encore été sorti.
1. Lire `ai-memory/VERSION.md` pour connaître sa version courante.
2. Identifier la plus haute version publiée, par le dépôt cloné ou par le web.
3. Lire le `MIGRATIONS.md` **à cette étiquette**, jamais celui de `main` ni d'un arbre de travail.
4. Appliquer **dans l'ordre** toutes les migrations postérieures à sa version.
5. Pour chaque migration : appliquer le changement de structure, laisser le contenu intact, et
   **lister ce qui a été touché**.
6. Mettre à jour `ai-memory/VERSION.md`, en y inscrivant l'étiquette et le commit d'alignement.
7. Signaler ce qu'il **n'a pas** pu faire seul : les zones manuelles de l'opérateur, et tout ce qui
   se passe hors du disque, c'est-à-dire le champ d'instructions de l'hôte et sa base de
   connaissances.
8. **Terminer par un rapport de migration en deux listes** : ce qu'il a changé, et ce que
   l'opérateur doit faire lui-même. La seconde liste n'est jamais implicite, et le recollage du
   NOYAU y figure en tête chaque fois que le NOYAU a bougé.

Une migration ne se fait jamais en silence. Si l'agent ne peut pas dire précisément ce qu'il a
changé, il n'a pas migré, il a réécrit.

> **Les règles d'écriture du gabarit ne sont pas ici.** Trois d'entre elles vivaient dans ce
> fichier, que seules les instances ouvrent : la règle des exemples, le format en quatre blocs d'une
> ligne de migration, et le contrôle du diff de `template/` avant publication. Elles s'adressent à
> qui écrit le gabarit, et elles sont désormais rassemblées dans `PUBLICATION.md`, à la racine du
> dépôt. <- déplacées le 09/09/2026, en 0.11.0.

---

## 0.59.0 → 0.60.0

### Ce qui change

Une délégation ajoutée, une autre précisée, un fichier facultatif. Aucune règle retirée.

- **« Choix courants »**, nouvelle ligne de « Délégations » (`capabilities.md`), décrite dans
  `noyau/delegations.md`. Un choix interne, réversible et recommandé est appliqué par l'agent, puis
  dit, au lieu d'attendre l'opérateur. Clients, argent, engagements, envois, sites en ligne,
  suppressions, droits et grades lui restent, et tout doute aussi.
- **`choix-courants.md`**, nouveau fichier facultatif : ce qui a été réglé ainsi, avec de quoi
  revenir en arrière.
- **« Intégration de la file »** : une session ouverte pour une seule mission (relève de paire,
  tâche, demande d'AIOS) intègre aussi la file avant de se fermer. Une session qu'AIOS ouvre pour la
  file seule ne crée aucun dépôt.
- **`noyau/maintenance-pilote.md`** : le pilote tranche le choix courant qu'un membre ne peut pas
  trancher seul.
- **`noyau/en-paire.md`**, « La relève légère », point 4 : le rappel de la file.
- **`README.md`** de l'instance : une ligne dans la couche INTERFACE.
- **Le NOYAU ne change pas** : rien à recoller.

### Ce que l'agent fait seul

**Archiver d'abord** (`noyau/migration.md`, point 4bis) : chaque fichier ci-dessous.

- **`noyau/delegations.md`**, **`noyau/maintenance-pilote.md`**, **`noyau/en-paire.md`** : les
  remplacer en entier par ceux de cette étiquette.
- **`capabilities.md`**, section « Délégations », et rien d'autre de la zone manuelle :
  - ajouter la ligne « Choix courants » telle que le gabarit la donne, en dernier, à `active`, avec
    `Où en est` vide ;
  - remplacer le bandeau de la section par celui du gabarit ;
  - **ne toucher à aucune autre ligne.** Une délégation `retirée` par l'opérateur reste `retirée`,
    « Intégration de la file » comprise.
- **`choix-courants.md`** : le créer d'après le gabarit, avec son tableau vide, sans la ligne
  d'exemple.
- **`README.md`** : la ligne `choix-courants.md`.
- **`VERSION.md`** : version courante 0.60.0, **Alignée sur**, ligne d'historique.

Le premier tri des points déjà ouverts se fait au démarrage suivant, pas pendant la migration.

### Ce que l'opérateur doit faire lui-même

Rien pour en bénéficier. Celui qui veut garder chaque choix écrit `retirée` sur la ligne « Choix
courants », ou le dit à l'agent. Celui qui avait retiré « Intégration de la file » la remet de la même
façon s'il veut que la file se vide seule.

### Comment vérifier

**Le texte** : `noyau/delegations.md` porte « ## Choix courants » et finit par
`[fin de delegations.md]`. `capabilities.md` porte la ligne « Choix courants », et chaque autre ligne
de « Délégations » est identique à celle d'avant. `choix-courants.md` finit par
`[fin de choix-courants.md]`. `VERSION.md` porte 0.60.0.

**La suite** : au démarrage suivant, l'agent relit ses points ouverts, règle ceux qui sont courants,
en donne la liste à l'ouverture, et ne laisse dans « En attente d'une décision » que ce qui touche un
sujet réservé ou ce qu'il n'a pas pu trancher.

### Ce que cette migration ne fait pas

Elle n'ouvre aucune capacité, ne change aucun grade ni la grille, ne remet en route aucune délégation
retirée, et ne règle aucun point ouvert.

---

## 0.58.0 → 0.59.0

### Ce qui change

Un module élargi, aucun fichier ajouté ni retiré.

- **`noyau/sous-agents.md`** : « La lecture confiée » devient « Le travail confié ». L'agent peut
  confier de lui-même un morceau délimité de sa tâche (lire, chercher, préparer un premier jet,
  relire à froid). Écrire, envoyer et décider restent interdits au sous-agent.
- **Fiches d'hôte** (claude, codex, gemini), section « Les sous-agents » : une ligne demande d'y
  penser au début d'une tâche longue. Celle de Claude dit quel type et quel modèle prendre.
- **`README.md`** de l'instance : la ligne `noyau/` dit « travail confié ».
- **Le NOYAU ne change pas** : rien à recoller.

### Ce que l'agent fait seul

**Archiver d'abord** (`noyau/migration.md`, point 4bis) : `noyau/sous-agents.md`, la fiche d'hôte,
`README.md` et `VERSION.md`.

- **`noyau/sous-agents.md`** : le remplacer en entier par celui de cette étiquette.
- **Fiche d'hôte** (chaque fiche présente dans `hotes/`) : remplacer la partie « Du gabarit » par
  celle de cette étiquette, sans toucher à « Constaté ici ».
- **`README.md`** : remplacer la ligne `noyau/` par celle du gabarit.
- **`VERSION.md`** : version courante 0.59.0, **Alignée sur**, ligne d'historique.

**Une règle de l'opérateur sur les sous-agents reste, et prime si elle est plus stricte**, qu'elle
soit dans `noyau-local.md` ou dans `learned-rules.md`. S'il a fermé la lecture confiée, tout le
travail confié est fermé. S'il l'a limitée à la lecture, elle le reste.

### Ce que l'opérateur doit faire lui-même

Rien. Celui qui veut garder l'ancienne limite le dit une fois à l'agent : « les sous-agents,
seulement pour lire ».

### Comment vérifier

**Le texte** : `noyau/sous-agents.md` porte « ## Le travail confié » et finit par
`[fin de sous-agents.md]`. La fiche d'hôte porte « En abordant une tâche longue », et sa partie
« Constaté ici » est identique à celle d'avant. `VERSION.md` porte 0.59.0.

**La suite** : à la première tâche longue, l'agent confie un morceau s'il y gagne, après avoir lu le
module. Si le résultat fonde ce qu'il présente, une ligne le dit, avec ce qu'il a vérifié.

### Ce que cette migration ne fait pas

Elle ne lance aucun sous-agent, n'ouvre aucune capacité et n'écrit rien au registre de
`capabilities.md`.

---

## 0.57.0 → 0.58.0

### Ce qui change

Ce qui peut sortir de deux fichiers au-dessus de leur plafond, et la place des explications de
`capabilities.md`. Aucune règle retirée.

- **`noyau/delegations.md`**, « Tri de volume » : au registre de `capabilities.md`, sortent sans
  validation ligne par ligne les lignes remplacées et les accords **épuisés** (cas unique, exécuté et
  vérifié ou sans objet), à des conditions écrites. Dans `VERSION.md`, l'historique peut descendre
  sous cinq lignes.
- **`noyau/capacites.md`**, nouveau module : comment se compte un grade et se tient le registre.
  C'est le texte qui était dans `capabilities.md`, repris tel quel.
- **`capabilities.md`** : ses bandeaux sont raccourcis, renvoient au module, et disent ce qui sort à
  la rotation. Environ 5 Ko de moins à lire à chaque session.
- **`README.md`** de l'instance : la ligne `noyau/` nomme le module.
- **`VERSION.md`** : la phrase de rotation dit ce qui peut sortir.
- **Le NOYAU ne change pas** : rien à recoller.

### Ce que l'agent fait seul

**Archiver d'abord** (`noyau/migration.md`, point 4bis) : `noyau/delegations.md`, `capabilities.md`,
`README.md` et `VERSION.md`.

- **`noyau/delegations.md`** : le remplacer en entier par celui de cette étiquette.
- **`noyau/capacites.md`** : le créer, identique à celui de cette étiquette. **Avant** de toucher à
  `capabilities.md`.
- **`capabilities.md`** : remplacer par ceux du gabarit les textes placés **hors des tableaux**, et eux
  seuls : bandeaux de gouvernance, de « Grades par compétence », du niveau 2 et du niveau 3, de « Délégations », du
  registre et de « Rotations » ; phrases autour de la grille ; note sous « Grades actuels » ; note
  sous le registre. **Aucune ligne de tableau ne change** : grille, catalogue, délégations, registre,
  ni les lignes `Compétence : …`, ni les interdits, ni les rotations déjà inscrites.
  **Un texte que l'opérateur a écrit ou modifié reste mot pour mot** : comparer chaque bandeau à celui
  du gabarit 0.57.0 avant de le remplacer. Il diffère (hors nom de l'opérateur) : garder ce qui est
  propre à l'instance, à sa place, et le lister dans le rapport.
- **`README.md`** : remplacer la ligne `noyau/` par celle du gabarit.
- **`VERSION.md`** : remplacer le bandeau « Plafond » par celui du gabarit ; version courante 0.58.0,
  **Alignée sur**, ligne d'historique.
- **Un écart assumé ou un point chaud qui attendait cette règle** : le relire à la session suivante,
  après le tri, et le fermer seulement si le fichier est repassé sous son plafond.

### Ce que l'opérateur doit faire lui-même

Rien. Celui qui préfère valider chaque ligne du registre passe « Tri de volume » à `retirée` : cela
vaut alors pour tous les fichiers.

### Comment vérifier

**Le texte** : `noyau/delegations.md` porte « Un accord épuisé » et finit par
`[fin de delegations.md]`. `noyau/capacites.md` finit par `[fin de capacites.md]`, et `capabilities.md`
le nomme en tête. Toutes les lignes de tableau de l'ancien `capabilities.md` se retrouvent à
l'identique dans le nouveau. Le bandeau de « Rotations » de `capabilities.md` porte « remplacées ou
épuisées ». `VERSION.md` porte 0.58.0.

**La suite** : à la session suivante, un `capabilities.md` au-dessus de son plafond perd ses accords
épuisés, les plus anciens d'abord, et s'arrête dès qu'il est repassé dessous. L'ouverture dit combien
de lignes sont sorties. Le fichier de rotation les porte à l'identique, avec
`délégation : tri de volume` dans l'en-tête.

### Ce que cette migration ne fait pas

Elle ne sort aucune ligne elle-même, n'ouvre et ne ferme aucune capacité, et ne remet pas à `active`
une délégation que l'opérateur a retirée.
Elle ne touche ni aux conditions, ni aux chiffres de la grille.

---

## 0.56.0 → 0.57.0

### Ce qui change

Un fichier facultatif ajouté, aucun retrait.

- **`modele.md`** : le modèle à utiliser sous chaque IA, `automatique` par défaut. AIOS le lit et
  l'écrit. Sans ce fichier, tout est automatique, comme avant.
- **`README.md`** de l'instance : une ligne `modele.md` dans la couche HÔTE.
- **Le NOYAU ne change pas** : rien à recoller.

### Ce que l'agent fait seul

**Archiver d'abord** (`noyau/migration.md`, point 4bis) : `README.md` et `VERSION.md`.

- **`modele.md`** : absent, le copier tel quel depuis le gabarit. **Déjà présent, ne pas y toucher** :
  l'opérateur a choisi un modèle dans AIOS avant cette migration.
- **`README.md`** : ajouter la ligne `modele.md` sous celle des fiches `hotes/`.
- **`VERSION.md`** : version courante 0.57.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

Rien.

### Comment vérifier

**Le texte** : `modele.md` porte une seule ligne `Claude : `, une seule `Codex : `, une seule
`Gemini : `, et finit par `[fin de modele.md]`. `VERSION.md` porte 0.57.0.

**La suite** : dans AIOS, la Carte montre « Son modèle : automatique » pour cet agent.

### Ce que cette migration ne fait pas

Elle ne choisit aucun modèle, et n'en propose aucun.

---

## 0.55.0 → 0.56.0

### Ce qui change

L'hôte Gemini, qui passe par Antigravity (CLI `agy`). Une instance qui ne tourne que sous Claude ou
Codex reçoit les mêmes fichiers, sans effet sur ses sessions.

- **`GEMINI.md`**, à la racine : sa ligne `Hôte` dit qu'elle l'emporte sur celle d'`AGENTS.md`,
  qu'Antigravity peut charger aussi.
- **`hotes/gemini.md`** : la partie « Du gabarit » décrit Antigravity, plus Gemini CLI.
- **Le NOYAU ne change pas** : rien à recoller. `CLAUDE.md` et `AGENTS.md` non plus.

### Ce que l'agent fait seul

**Archiver d'abord** (`noyau/migration.md`, point 4bis) : `GEMINI.md` de la racine, `hotes/gemini.md`
et `VERSION.md`.

- **`GEMINI.md`**, à la racine : remplacer sa ligne `Hôte` par celle d'`entrees/GEMINI.md` à cette
  étiquette, sur une seule ligne. Le nom de l'agent, dans le titre, ne bouge pas. Fichier absent :
  le copier depuis `entrees/`, nom de l'agent rempli.
- **`hotes/gemini.md`** : remplacer la partie « Du gabarit » par celle de cette étiquette. Ne pas
  toucher à « Constaté ici ».
- **`VERSION.md`** : version courante 0.56.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

Rien.

### Comment vérifier

**Le texte** : la ligne `Hôte` de `GEMINI.md` nomme Antigravity et `AGENTS.md`. Lignes `@`, ligne
`Hôte` et fiche nommée retirées, les trois points d'entrée sont toujours identiques.
`hotes/gemini.md` finit par `[fin de gemini.md]`. `VERSION.md` porte 0.56.0.

**La suite** : à la première session sous Antigravity, l'agent nomme `hotes/gemini.md` comme sa fiche
d'hôte, et la ligne `Hôte` du journal dit Gemini, pas Codex.

### Ce que cette migration ne fait pas

Elle ne prouve pas que l'instance tourne sous Antigravity : c'est la première session réelle qui le
dira. Elle ne change ni règle, ni grade, ni capacité.

---

## 0.54.0 → 0.55.0

### Ce qui change

Un assouplissement, aucun retrait.

- **La mise à jour par le pilote aboutit sans opérateur** : `noyau/en-paire.md`, « La mise à jour
  demandée par le coordinateur », point 3. Avec « Mise à jour à la demande du coordinateur »
  `OUVERT`, le membre écrit la migration depuis une tâche programmée, par remplacement, même si
  « Remplacement sans opérateur » est `VERROUILLÉ`. Un hôte qui ne peut pas réécrire répond
  `attend un hôte qui écrit`, et AIOS ouvre la session de mise à jour du membre sur le poste.
- `noyau/maintenance-pilote.md`, « La mise à jour par le pilote », le rappelle.
- `capabilities.md` : la description de « Mise à jour à la demande du coordinateur » le dit.
- **Le NOYAU ne change pas** : rien à recoller.

### Ce que l'agent fait seul

- **`noyau/en-paire.md`**, **`noyau/maintenance-pilote.md`** : les remplacer en entier par ceux de
  cette étiquette, après les avoir archivés (`noyau/migration.md`, point 4bis).
- **`capabilities.md`** : dans la ligne « Mise à jour à la demande du coordinateur », remplacer la
  seule cellule de description par celle du gabarit. Ni la condition, ni le statut. Rien d'autre.
- **`VERSION.md`** : version courante 0.55.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

Rien. Mettre AIOS à jour pour qu'il ouvre lui-même, à la tournée du pilote, la session de mise à
jour d'un membre qui ne peut pas écrire depuis sa tâche.

### Comment vérifier

**Le texte** : `noyau/en-paire.md`, point 3 de « La mise à jour demandée par le coordinateur »,
porte « Sans opérateur aussi » et `attend un hôte qui écrit`, et finit par `[fin de en-paire.md]`.
`VERSION.md` porte 0.55.0.

**La suite** : à la mission `U` suivante, un membre qui tourne sur le poste migre depuis sa tâche
programmée. Un membre qui tourne dans le cloud répond `attend un hôte qui écrit`, puis migre dans la
session qu'AIOS lui ouvre.

### Ce que cette migration ne fait pas

Elle n'ouvre « Mise à jour à la demande du coordinateur » pour personne, et n'ouvre pas
« Remplacement sans opérateur » : hors migration, un run sans opérateur écrit comme avant.

---

## 0.53.0 → 0.54.0

### Ce qui change

La forme des champs que le code lit (AIOS, l'écran), pas leur contenu. Rien d'autre.

- **`VERSION.md`** : l'en-tête n'est plus un tableau à deux colonnes. Une clé par ligne, en début de
  ligne, sans puce ni gras : `Version courante : 0.54.0`, et de même `Gabarit`, `Dépôt de
  référence`, `Copie locale`, `Instance`, `Posée le`, `Alignée sur`, `Écran`. Un bandeau dit la
  forme.
- **`capabilities.md`, « Grades actuels »** : le tableau devient une ligne par compétence,
  `Compétence : <identifiant : nom> · Grade : <grade> · Depuis le : <jj/mm/aaaa> · Accordé par :
  <qui>`. Un bandeau dit la forme et le vocabulaire du grade.
- **Intitulés figés** : un bandeau d'une ou deux lignes au-dessus de chaque tableau qu'AIOS lit par
  le nom de ses colonnes (points chauds, « En attente d'une décision » du rapport, registre,
  délégations, « Les membres » de `equipe.md`, « Mes paires » de `paire.md`). Les colonnes ne
  changent pas.
- **Le NOYAU ne change pas** : rien à recoller.

### Ce que l'agent fait seul

**Archiver d'abord** (`noyau/migration.md`, point 4bis) : `VERSION.md`, `capabilities.md`, `operational-state.md`,
`report.md`, et s'ils existent `equipe.md` et `paire.md`, dans `_archive/migration/0.53.0-vers-0.54.0-<date>/`.

- **`VERSION.md`** : réécrire l'en-tête en lignes `Clé : valeur`, **mêmes valeurs**, gras et
  accents graves autour du numéro retirés (`**0.53.0**` devient `0.53.0`). Copier le bandeau du
  gabarit sous ces lignes. L'historique, les écarts et les rotations ne bougent pas.
- **`capabilities.md`** : chaque ligne du tableau « Grades actuels » devient une ligne
  `Compétence : … · Grade : … · Depuis le : … · Accordé par : …`, **mêmes valeurs**, une compétence
  par ligne. Le grade s'écrit en clair, un seul mot (`**junior**` devient `junior`). Une précision
  qui débordait de la cellule `Grade` ne se perd pas : elle va au registre, sur la ligne de la
  décision, ou au journal. Copier le bandeau du gabarit au-dessus.
- **Les tableaux à intitulés figés** : copier chaque bandeau au-dessus de son tableau. Puis
  **vérifier les intitulés** : une colonne renommée reprend son nom figé, dans l'ordre du gabarit ;
  une colonne en plus reste, après les colonnes figées. Vérifier aussi les valeurs figées : `Type`
  d'un point chaud à `décision` ou `attente` ; dans le registre, une demande non tranchée porte
  exactement `en attente` dans `Décision` (une précision part dans `Rappels` ou au journal) ;
  `Relançable`, `Décisions`, `Consignes` de `equipe.md` à `oui` ou `non` ; `Mon rôle` de `paire.md`
  à `pilote` ou `exécutant`. Une valeur que l'agent ne sait pas ramener sans trancher reste telle
  quelle, et part dans le rapport de migration comme question à l'opérateur.
- **`mistakes.md`** : rien à réécrire. Vérifier seulement que chaque erreur porte une, et une
  seule, ligne `Statut : ouverte | corrigée | résolue` en début de ligne.
- **`VERSION.md`** : version courante 0.54.0, **Alignée sur**, ligne d'historique qui liste les
  lignes touchées.

### Ce que l'opérateur doit faire lui-même

Rien, sauf répondre aux questions que le rapport de migration pose, s'il en pose. Le NOYAU n'a pas
bougé. Mettre AIOS à jour pour que son Docteur contrôle la nouvelle forme.

### Comment vérifier

**Le texte** : `VERSION.md` porte la ligne `Version courante : 0.54.0`, en début de ligne, et plus de
tableau d'en-tête. « Grades actuels » n'a plus de tableau : une ligne `Compétence : …` par
compétence, autant qu'avant, avec les mêmes grades et les mêmes dates. Chaque tableau lu par AIOS a
son bandeau.

**La suite** : dans AIOS, le Docteur de l'agent ne signale aucun « Champ lu par AIOS hors de sa
forme fixe ». Les grades et la version affichés sont ceux d'avant la migration.

### Ce que cette migration ne fait pas

Elle ne change aucune valeur : ni un grade, ni une date, ni une décision, ni une colonne. Elle ne
renumérote rien, n'ouvre aucune capacité et ne touche ni aux règles ni au NOYAU.

---

## 0.52.0 → 0.53.0

### Ce qui change

Des ajouts, aucun retrait.

- **La réunion d'équipe** : nouveau module `noyau/reunion.md` ; NOYAU §0, point 3 (son déclencheur) ;
  `noyau/coordination.md`, point 14.
- **`report.md`** : nouvelle section « Retour d'expérience », avant « Non couvert » ;
  `noyau/rapport.md`, point 9bis.
- **`capabilities.md`** : nouvelle capacité « Bonnes pratiques de l'équipe », `VERROUILLÉ` ; la note
  de zone manuelle la nomme parmi les lignes qu'un reçu AIOS ouvre.
- **`bonnes-pratiques.md`** : chez un coordinateur seulement (celui qui a un `equipe.md`).
- **`README.md`** de l'instance : la ligne `noyau/`, et chez un coordinateur les lignes
  `bonnes-pratiques.md` et `reunion/<date>/`.

### Ce que l'agent fait seul

- **`noyau/reunion.md`**, **`noyau/rapport.md`**, **`noyau/coordination.md`** : les remplacer,
  identiques à ceux de cette étiquette.
- **`capabilities.md`** : ajouter la ligne « Bonnes pratiques de l'équipe », à `VERROUILLÉ`, juste
  avant « Consignes du coordinateur », et la phrase de la note de zone manuelle. Rien d'autre.
- **`report.md`** : au prochain rapport, la section « Retour d'expérience » (§5bis, point 10).
- **Chez un coordinateur** : créer `bonnes-pratiques.md` d'après le gabarit, sans aucune ligne de
  pratique (l'exemple entre chevrons reste tel quel jusqu'à la première réunion).
- **`README.md`** de l'instance : les lignes ci-dessus.
- **NOYAU** : préparer la nouvelle copie (`noyau/migration.md`).
- **`VERSION.md`** : version courante 0.53.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet (AIOS : « Copier les Instructions
  complètes »), **sauf** pour un projet qui a les Instructions-pointeur : rien à recoller.
- Pour chaque membre qui doit suivre les bonnes pratiques : cocher, une fois, « Suit les bonnes
  pratiques de l'équipe » dans AIOS (ou « Pour toute l'équipe »). Sans cela, le membre donne ses
  retours mais n'applique rien.

### Comment vérifier

**Le texte** : le NOYAU nomme `noyau/reunion.md` au §0, point 3. `noyau/reunion.md` finit par
`[fin de reunion.md]`. `capabilities.md` porte « Bonnes pratiques de l'équipe » à `VERROUILLÉ`. Chez
un coordinateur, `bonnes-pratiques.md` finit par `[fin de bonnes-pratiques.md]`. `VERSION.md` porte
0.53.0.

**La suite** : le rapport suivant de chaque membre porte « Retour d'expérience ». La première
réunion lancée par AIOS écrit `reunion/<date>/propositions.md`, puis, après le verdict du
Responsable qualité, `reunion/<date>/resume.md`.

### Ce que cette migration ne fait pas

Elle ne touche ni aux règles, ni aux grades, ni aux autres capacités, ni à `equipe.md` ou
`paire.md`. Elle n'ouvre la capacité de personne.

## 0.51.0 → 0.52.0

### Ce qui change

Un ajout, aucun retrait.

- **Les répliques du salon** : nouveau fichier `repliques.md` dans `ai-memory/`, écrit par
  l'agent ; nouveau module `noyau/salon.md` ; NOYAU §0, point 7bis (le déclencheur : absent ou
  écrit il y a plus de quatorze jours).
- **`README.md`** de l'instance : une ligne `repliques.md` dans la couche INTERFACE, et la ligne
  `noyau/` de la carte des fichiers.

### Ce que l'agent fait seul

- **`noyau/salon.md`** : le créer, identique à celui de cette étiquette.
- **`repliques.md`** : le créer d'après le gabarit, et l'écrire tout de suite selon
  `noyau/salon.md` (date du jour, six à huit répliques, rien de confidentiel).
- **`README.md`** de l'instance : les deux lignes ci-dessus.
- **NOYAU** : préparer la nouvelle copie (`noyau/migration.md`).
- **`VERSION.md`** : version courante 0.52.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet (AIOS : « Copier les Instructions
  complètes »), **sauf** pour un projet qui a les Instructions-pointeur : rien à recoller.
- Relire les premières répliques une fois. Une ligne de trop : la dire à l'agent, qui la retire.

### Comment vérifier

**Le texte** : le NOYAU porte le point 7bis du §0 et nomme `noyau/salon.md`. `noyau/salon.md`
finit par `[fin de salon.md]`. `repliques.md` porte une date **Écrites le**, six à huit lignes
`- `, et finit par `[fin de repliques.md]`. `VERSION.md` porte 0.52.0.

**La suite** : dans AIOS, au salon du Plateau, la bulle de l'agent affiche ses répliques au lieu
de « … ». Quatorze jours plus tard, une session qui peut écrire les renouvelle.

### Ce que cette migration ne fait pas

Elle ne touche ni aux règles, ni aux grades, ni aux capacités, ni à `equipe.md` ou `paire.md`.
Les répliques ne sont pas une mémoire : rien au journal ni au score.

## 0.50.0 → 0.51.0

### Ce qui change

Un motif de relance ajouté, un signalement ajouté, aucun retrait.

- **Le pilote relance un membre dont une réponse attend d'être relevée** : `noyau/coordination.md`,
  point 5, qui liste désormais les motifs d'une relance. Une réponse que le coordinateur a
  adressée (mission `D`, `C` ou `U`), déposée après le dernier passage du membre, suffit, même si
  son rapport est encore valable.
- **Une tâche qui ne tourne plus se signale** : `noyau/coordination.md`, point 2. Sans horaire,
  désactivée, ou sans déclenchement depuis plus de deux fois son intervalle : le coordinateur le
  dit en tête de son rapport. Remettre un horaire reste le geste de l'opérateur.

### Ce que l'agent fait seul

- **`noyau/coordination.md`** : le remplacer en entier par celui de cette étiquette, après l'avoir
  archivé (`noyau/migration.md`, §6bis, point 4bis).
- **`VERSION.md`** : version courante 0.51.0, **Alignée sur**, ligne d'historique.
- **Chez un coordinateur seulement** : relire la cellule `Condition` de chaque capacité « Relance
  seule » de `capabilities.md`. Si elle limite les motifs (« seulement quand le rapport du membre
  est périmé ou absent », par exemple), ne pas la toucher : c'est la zone manuelle. Le signaler à
  l'opérateur, avec la cellule élargie à dicter (ci-dessous).

### Ce que l'opérateur doit faire lui-même

Rien pour un membre. Le NOYAU n'a pas bougé : aucun recollage.

Chez un coordinateur dont la condition de « Relance seule » limite les motifs, s'il veut le nouveau
motif : dicter l'ajout, dans la même cellule, de « ou une réponse que je lui ai adressée (mission D,
C ou U) attend d'être relevée, déposée après son dernier passage ». Sans cette dictée, l'ancienne
condition l'emporte et le coordinateur propose ces relances au lieu de les faire.

### Comment vérifier

**Le texte** : `noyau/coordination.md` porte « Une tâche qui ne tourne plus » au point 2 et
« attend d'être relevée » au point 5, et finit par `[fin de coordination.md]`. `VERSION.md` porte
0.51.0.

**La suite** : au passage suivant, une réponse déposée chez un membre qui n'a pas tourné depuis
donne une relance (ou sa proposition, sans la capacité), et une tâche sans horaire figure en tête
du rapport du pilote.

### Ce que cette migration ne fait pas

Elle n'ouvre « Relance seule » pour aucun membre, ne remet l'horaire d'aucune tâche, et ne lève
aucune limite : une relance par membre et par jour, jamais pendant un passage en cours, rien
d'écrit chez le membre.

## 0.49.1 → 0.50.0

### Ce qui change

Un assouplissement, aucun retrait.

- **Le pilote relance lui-même pendant sa tournée** : `noyau/coordination.md`, point 5. Avec la
  capacité « Relance seule » ouverte pour un membre, le coordinateur déclenchait seulement depuis
  un run de sa tâche programmée. Il le fait aussi pendant une tournée lancée par AIOS, dont la
  demande commence par `[tournée du pilote · AIOS`, aux mêmes conditions. Sans moyen de
  déclencher depuis cette session, il liste les relances qu'il aurait faites.

### Ce que l'agent fait seul

- **`noyau/coordination.md`** : le remplacer en entier par celui de cette étiquette, après l'avoir
  archivé (`noyau/migration.md`, §6bis, point 4bis).
- **`VERSION.md`** : version courante 0.50.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

Rien. Le NOYAU n'a pas bougé : aucun recollage. Une instance en 0.49.0 suit cette section aussi
(0.49.1 n'a pas touché `template/`).

### Comment vérifier

**Le texte** : `noyau/coordination.md`, point 5, nomme `[tournée du pilote · AIOS` et finit par
`[fin de coordination.md]`. `VERSION.md` porte 0.50.0.

**La suite** : à la tournée suivante, le rapport du pilote porte une ligne `relancé_par` chez chaque
membre relancé, ou la liste des relances qu'il n'a pas pu déclencher.

### Ce que cette migration ne fait pas

Elle n'ouvre « Relance seule » pour aucun membre, et ne change ni `Relançable` dans `equipe.md`,
ni les limites de la relance (une par jour, jamais pendant un passage en cours, rien chez le
membre).

## 0.48.0 → 0.49.0

### Ce qui change

Un ajout, aucun retrait.

- **La mise à jour par le pilote s'accorde d'un clic** : la capacité « Mise à jour à la demande du
  coordinateur », qui existe déjà, s'ouvre aussi par un reçu AIOS `mise-a-jour-pilote-…json`.
  `noyau/maintenance-pilote.md` (nouvelle section « La mise à jour par le pilote ») ; condition de
  la capacité dans `capabilities.md` et note du registre ; NOYAU §0, point 3 (le déclencheur
  nomme le nouveau reçu) ; `noyau/en-paire.md`, « La mise à jour demandée par le coordinateur »,
  point 2 ; `noyau/coordination.md`, point 13.
- **Toute migration archive d'abord ce qu'elle remplace**, et se défait d'un mot :
  `noyau/migration.md`, §6bis, point 4bis.

### Ce que l'agent fait seul

- **`noyau/maintenance-pilote.md`**, **`noyau/migration.md`**, **`noyau/en-paire.md`**,
  **`noyau/coordination.md`** : les remplacer en entier par ceux de cette étiquette. Dès cette
  migration, applique le point 4bis du nouveau `noyau/migration.md` : archive chaque fichier avant
  de le toucher.
- **`capabilities.md`** : dans la ligne « Mise à jour à la demande du coordinateur », remplacer la
  seule cellule `Condition` par celle du gabarit, sans toucher au `Statut`. Remplacer la note sous
  le registre par celle du gabarit. Ne toucher à rien d'autre de la zone manuelle.
- **NOYAU** : préparer la nouvelle copie (`noyau/migration.md`).
- **`VERSION.md`** : version courante 0.49.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet (AIOS : « Copier les Instructions
  complètes »), **sauf** pour un projet qui a les Instructions-pointeur : rien à recoller.
- **S'il le veut, laisser le pilote mettre l'agent à jour** : dans AIOS, Réglages du compagnon,
  « <pilote> peut le mettre à jour », ou « Pour toute l'équipe » chez le pilote. Sans rien faire,
  rien ne change.

### Comment vérifier

**Le texte** : le NOYAU nomme `mise-a-jour-pilote-…json` au point 3 du §0. `noyau/migration.md`
porte le point 4bis. `noyau/maintenance-pilote.md` porte « La mise à jour par le pilote » et finit
par `[fin de maintenance-pilote.md]`. `VERSION.md` porte 0.49.0. `_archive/migration/0.48.0-vers-0.49.0-…/`
contient l'état d'avant des fichiers touchés.

**La suite** : après le clic, la session suivante du membre inscrit « Mise à jour à la demande du
coordinateur » `OUVERT par reçu AIOS`. À la prochaine étiquette, le pilote lui ouvre une mission
`U`, et le membre migre seul, sauf ce qui attend un accord.

### Ce que cette migration ne fait pas

Elle n'ouvre la capacité pour personne, et ne touche ni à `equipe.md`, ni à `paire.md`, ni aux
grades.

---

## 0.47.0 → 0.48.0

### Ce qui change

Un ajout, aucun retrait.

- **La maintenance par le pilote** : nouveau module `noyau/maintenance-pilote.md` ; nouvelle
  capacité « Maintenance par le pilote » au niveau 1 de `capabilities.md`, `VERROUILLÉ`, et la
  note du registre (« à six exceptions ») ; NOYAU §0, point 3 (le déclencheur) ;
  `noyau/en-paire.md`, « La consigne du coordinateur », point 5 ; `noyau/coordination.md`,
  point 13.
- **`README.md`** de l'instance : la ligne `noyau/` de la carte des fichiers.

### Ce que l'agent fait seul

- **`noyau/maintenance-pilote.md`** : le créer, identique à celui de cette étiquette.
- **`noyau/en-paire.md`**, **`noyau/coordination.md`** : les remplacer en entier par ceux de cette
  étiquette.
- **`capabilities.md`** : ajouter la ligne « Maintenance par le pilote » au niveau 1, juste avant
  « Consignes du coordinateur », à `VERROUILLÉ`, telle que le gabarit la donne. Remplacer la note
  sous le registre par celle du gabarit. Ne toucher à rien d'autre de la zone manuelle.
- **`README.md`** de l'instance : la ligne `noyau/` de la carte des fichiers.
- **NOYAU** : préparer la nouvelle copie (`noyau/migration.md`).
- **`VERSION.md`** : version courante 0.48.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet (AIOS : « Copier les Instructions
  complètes »), **sauf** pour un projet qui a les Instructions-pointeur : rien à recoller.
- **S'il le veut, confier la maintenance d'un agent à son pilote** : dans AIOS, Réglages du
  compagnon, l'interrupteur « <pilote> peut décider de sa maintenance », ou « Pour toute
  l'équipe » chez le pilote. Sans rien faire, rien ne change : la capacité reste `VERROUILLÉ`.

### Comment vérifier

**Le texte** : le NOYAU porte « lis `noyau/maintenance-pilote.md` » au point 3 du §0.
`capabilities.md` porte la ligne « Maintenance par le pilote », `VERROUILLÉ`.
`noyau/maintenance-pilote.md` finit par `[fin de maintenance-pilote.md]`. `VERSION.md` porte
0.48.0.

**La suite** : après l'interrupteur, la session suivante du membre inscrit au registre
`OUVERT par reçu AIOS`, et ses points de maintenance partent au pilote par une mission `D`.

### Ce que cette migration ne fait pas

Elle n'ouvre la capacité pour personne, et ne touche ni à `equipe.md`, ni à `paire.md`, ni aux
grades.

---

## 0.46.0 → 0.47.0

### Ce qui change

Quatre délégations de plus, une qui change, et un plafond corrigé. Aucun retrait.

- **Délégations** : quatre lignes nouvelles dans « Délégations » de `capabilities.md`
  (**Doublons de synchro**, **Intégration de la file**, **Règles dormantes**, **Découpe préparée**),
  toutes `active`. **Tri de volume** part dès le plafond (+0 %) au lieu du double, et s'applique
  aussi sans opérateur. Le bandeau de la section dit ce qu'une délégation peut ouvrir. Le module
  `noyau/delegations.md` est réécrit.
- **NOYAU** : §0 point 3 (une ligne `active` l'emporte, dans ses limites, sur ce que le NOYAU fait
  proposer, déposer ou laisser à l'opérateur) ; §5, tableau du budget (le plafond de la fiche d'hôte
  porte sur « Constaté ici ») ; §5quater, « Intégrer », point 4.

### Ce que l'agent fait seul

- **`noyau/delegations.md`** : le remplacer en entier par celui de cette étiquette.
- **`capabilities.md`**, section « Délégations », et rien d'autre de la zone manuelle :
  - ajouter les quatre lignes nouvelles telles que le gabarit les donne, à `active`, `Où en est`
    vide, dans l'ordre du gabarit ;
  - **Tri de volume** : si son seuil porte encore `+100 %`, la valeur posée par la 0.46.0, remplacer
    la ligne par celle du gabarit, en gardant `État` et `Où en est`. Si l'opérateur a changé le
    seuil, garder son seuil et ne remplacer que « Ce que l'agent fait seul » ;
  - **Intégration** : ne rien changer ;
  - remplacer la dernière phrase du bandeau (« Une délégation n'ouvre jamais… ») par celle du
    gabarit.
- **NOYAU** : préparer la nouvelle copie (`noyau/migration.md`).
- **`VERSION.md`** : version courante 0.47.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet (AIOS : « Copier les Instructions
  complètes »), **sauf** pour un projet qui a les Instructions-pointeur : rien à recoller.
- **Retirer les délégations qu'il ne veut pas**, en écrivant `retirée` dans leur `État`, et changer
  un seuil s'il le veut. **Règles dormantes** est la seule qui change un statut : une règle
  `hypothèse` ou `provisoire` sans usage depuis 60 jours passe `archivé`, et revient d'un mot. Sans
  rien faire, les cinq s'appliquent dès la session suivante, et la nuit aussi.

### Comment vérifier

**Le texte** : le NOYAU porte « elle l'emporte sur ce que ce NOYAU fait proposer » au point 3 du
§0, « sa partie « Constaté ici » » au tableau du §5 et « « Intégration de la file » `active` : un
point chaud » au §5quater. `capabilities.md` porte six lignes dans « Délégations ».
`noyau/delegations.md` porte la section « Découpe préparée » et finit par
`[fin de delegations.md]`. `VERSION.md` porte 0.47.0.

**La suite** : à l'ouverture suivante, une ligne `Par délégation : …` par délégation appliquée,
avec la taille avant et après pour un tri. `_a-integrer/` ne garde que les dépôts qui ont une
raison écrite. Les questions qu'ils posaient sont des points chauds `décision`.

### Ce que cette migration ne fait pas

Elle n'applique aucune délégation : la session suivante le fera, au rituel. Elle ne touche ni au
catalogue, ni aux grades, ni au registre, ni à `noyau-local.md`.

---

## 0.45.1 → 0.46.0

### Ce qui change

Deux ajouts, aucun retrait.

- **Les délégations** : section « Délégations » de `capabilities.md` (avec une phrase du bandeau
  de gouvernance et la note du registre), nouveau module `noyau/delegations.md`, NOYAU §0 points 3
  et 3quater.
- **`README.md`** de l'instance : la ligne `noyau/` de la carte des fichiers nomme les délégations.
- **Les Instructions-pointeur** : nouveau `entrees/INSTRUCTIONS-PROJET.md`, à coller une fois dans
  les Instructions d'un projet claude.ai à la place du NOYAU complet ; `noyau/recollage.md`,
  `noyau/migration.md` (point 6) et `hotes/claude.md` le connaissent. Facultatif, non prouvé.

### Ce que l'agent fait seul

- **`noyau/delegations.md`** : le créer, identique à celui de cette étiquette.
- **`CLAUDE.md`** à la racine : retirer les lignes `@ai-memory/README.md` et
  `@ai-memory/hotes/claude.md`, garder celles du NOYAU et de `noyau-local.md` (point 1ter : c'est le
  `CLAUDE.md` de cette étiquette). Claude Code plafonne l'ensemble importé à 150 000 caractères.
- **`noyau/recollage.md`**, **`noyau/migration.md`** : les remplacer en entier par ceux de cette
  étiquette. **`hotes/claude.md`** : remplacer la partie « Du gabarit », sans toucher à « Constaté
  ici ».
- **`capabilities.md`** : ajouter la section « Délégations » telle que le gabarit la donne, avant
  « Interdits absolus », ses deux lignes à `active` et leur `Où en est` vide, comme le gabarit : les délégations sont
  actives par défaut. C'est la seule écriture de l'agent dans cette section. Remplacer la phrase du bandeau de gouvernance sur le statut
  `OUVERT` et la note sous le registre (« à cinq exceptions ») par celles du gabarit. Ne toucher à
  rien d'autre de la zone manuelle.
- **`README.md`** de l'instance : la ligne `noyau/` de la carte des fichiers.
- **NOYAU** : préparer la nouvelle copie (`noyau/migration.md`).
- **`VERSION.md`** : version courante 0.46.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet (AIOS : « Copier les Instructions
  complètes », qui contrôle les marqueurs, puis coller).
- **Ou, pour un agent dont chaque session lit le dossier, essayer le pointeur** : coller une
  dernière fois `entrees/INSTRUCTIONS-PROJET.md`, nom et chemin remplis (AIOS : « Copier le
  pointeur »). Les migrations suivantes n'auront plus rien à recoller pour ce projet. Un agent
  d'abord, puis les autres s'il tient (`INSTALLATION.md`, étape 4).
- **Retirer les délégations qu'il ne veut pas**, en écrivant `retirée` dans leur `État`, et changer
  un seuil s'il le veut. Sans rien faire, elles s'appliquent dès la session suivante.

### Comment vérifier

**Le texte** : le NOYAU porte « Une ligne `active` de « Délégations » » au point 3 du §0 et « Une
délégation « Tri de volume » active remplace ce point » au point 3quater. `capabilities.md` porte la
section « Délégations », ses deux lignes à `active`. `noyau/delegations.md` finit par
`[fin de delegations.md]`. `noyau/recollage.md` porte « Avec les Instructions-pointeur, rien à
recoller ». `VERSION.md` porte 0.46.0.

**Le pointeur**, s'il est collé : dans une conversation neuve, la question de l'étape 5
d'`INSTALLATION.md`. L'agent répond sous son nom et décrit son rituel ; sans le dossier, il dit
qu'il ne peut pas lire sa mémoire et ne fait rien d'autre.

**La suite** : l'ouverture de session suivante dit `Par délégation : …` quand un seuil est
atteint, ou rien s'il ne l'est pas.

### Ce que cette migration ne fait pas

Elle n'ouvre aucune capacité et ne lance aucune rotation : la session suivante le fera, au rituel,
si un seuil est atteint. Elle ne touche ni au catalogue, ni aux grades, ni au registre.

---

## 0.44.0 → 0.45.0

### Ce qui change

Deux ajouts, aucun retrait.

- **La famille d'une erreur** : champ `Famille` dans `mistakes.md` (bandeau et schéma), NOYAU §1
  et §4bis point 11, `FORMAT.md`, écran.
- **La date de verdict** : NOYAU §0 point 3quinquies et §6quater point 5bis,
  `noyau/en-paire.md`, `noyau/rapport.md` (point 10bis), bandeau d'`operational-state.md`.
- **`NOYAU-pourquoi.md`** : §1 et §6quater.

### Ce que l'agent fait seul

- **`noyau/en-paire.md`**, **`noyau/rapport.md`** et **`NOYAU-pourquoi.md`** : les remplacer en
  entier par ceux de cette étiquette.
- **`mistakes.md`** : remplacer le bandeau et le schéma d'une entrée par ceux du gabarit, sans
  toucher aux entrées. Aucune famille n'est posée rétroactivement : une entrée la reçoit à son
  prochain mouvement (statut, récidive, rotation) et porte `non classée` d'ici là.
- **`operational-state.md`** : remplacer le bandeau des points chauds par celui du gabarit. Aucune
  date de verdict n'est posée rétroactivement.
- **Écran** (si l'instance en a un) : remplacer `compagnon.html` par celui de cette étiquette.
- **NOYAU** : préparer la nouvelle copie (`noyau/migration.md`).
- **`VERSION.md`** : version courante 0.45.0, **Alignée sur**, ligne d'historique.

Si `noyau-local.md` porte déjà une classification des erreurs ou une échéance des essais, ne la
retire pas : elle reste si elle durcit. Si elle se contente de doubler le gabarit, propose de la
retirer.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet, sauf si AIOS a posé la copie et
  contrôlé ses marqueurs (`noyau/recollage.md`).

### Comment vérifier

**Le texte** : le NOYAU porte « Classe chaque erreur dans sa `Famille` » au §1, le point 11 du
§4bis et le point 5bis du §6quater. `mistakes.md` porte « **Trois familles** » au bandeau et
`Famille` dans le schéma. `VERSION.md` porte 0.45.0.

**La suite** : la première erreur écrite ou mise à jour porte une famille, dite au bloc de fin de
session. La première passe de contrôle porte le tableau par famille.

### Ce que cette migration ne fait pas

Elle ne classe aucune erreur existante, ne pose aucune date de verdict, n'ajoute aucune colonne
aux tableaux et ne touche ni à `Catégorie`, ni au registre de `capabilities.md`.

---

## 0.43.0 → 0.44.0

### Ce qui change

Un ajout, aucun retrait. Le NOYAU ne change pas.

- **La lecture confiée** : nouveau module `noyau/sous-agents.md`, déclenché par la fiche d'hôte.
- **Fiches d'hôte** (claude, codex, gemini) : nouvelle section « Les sous-agents » dans la partie
  « Du gabarit ».
- **`README.md`** : la carte des modules nomme la lecture confiée.

### Ce que l'agent fait seul

- **`noyau/sous-agents.md`** : le copier depuis cette étiquette.
- **Fiche d'hôte** (claude, codex ou gemini, celle de l'instance) : remplacer la partie
  « Du gabarit » par celle de cette étiquette, sans toucher à « Constaté ici ».
- **`README.md`** : mettre à jour la carte des modules.
- **`VERSION.md`** : version courante 0.44.0, **Alignée sur**, ligne d'historique.

Si `noyau-local.md` porte déjà une règle sur les sous-agents, ne la retire pas : elle reste, et
elle prime si elle durcit le module. Si elle le desserre (un sous-agent qui écrit, un résultat
utilisé sans vérification), elle n'a aucun effet : signale-la à l'opérateur et propose de la
retirer.

### Ce que l'opérateur doit faire lui-même

- **Rien.** Le NOYAU ne change pas : pas de recollage. Ouvrir une nouvelle conversation suffit pour
  que la fiche d'hôte remplacée soit lue.

### Comment vérifier

**Le texte** : `noyau/sous-agents.md` existe et finit par `[fin de sous-agents.md]`. La fiche
d'hôte contient « ### Les sous-agents », avant « ### Un geste que l'hôte refuse », et finit par son
marqueur. `VERSION.md` porte 0.44.0.

**La suite** : à la première lecture confiée, la session lit le module avant de lancer le
sous-agent. Une absence rapportée par un sous-agent est contre-prouvée avant d'être dite.

### Ce que cette migration ne fait pas

Elle ne lance aucun sous-agent, n'ouvre aucune capacité et n'écrit rien au registre de
`capabilities.md`. Elle ne touche ni au NOYAU, ni à l'écran, ni à `report.md`.

---

## 0.42.0 → 0.43.0

### Ce qui change

Cinq ajouts, aucun retrait.

- **Les heures** : prises à l'outil, juste avant de nommer ou d'horodater, recopiées par
  extraction (NOYAU §5 ; `noyau/sans-poste.md`, `noyau/en-paire.md`, `noyau/rapport.md`).
- **Le recollage** : AIOS pose la copie et contrôle ; à défaut, l'opérateur. L'agent ne pose
  jamais (`noyau/recollage.md`).
- **Un geste refusé deux fois** dans le même contexte : désactivé dans la fiche d'hôte, jusqu'à
  un essai avec l'opérateur.
- **Une observation sans motif** au bout de trente jours : sortie vers « Clos », sans hypothèse
  (NOYAU §3, §4bis point 10).
- **Une mission de correction** : le pilote ouvre, l'exécutant corrige chez lui
  (`noyau/en-paire.md`).
- **NOYAU** : §3 (échéance), §4bis point 10, §5 « Les heures », exception de « Ce qui ne sort
  jamais », déclencheur du recollage. **`NOYAU-pourquoi.md`**. **`README.md`** (carte des
  modules). **`INSTALLATION.md`** (AIOS peut poser la copie).

### Ce que l'agent fait seul

- **`noyau/en-paire.md`**, **`noyau/sans-poste.md`**, **`noyau/rapport.md`**,
  **`noyau/coordination.md`** et **`NOYAU-pourquoi.md`** : les remplacer en entier par ceux de
  cette étiquette.
- **`noyau/recollage.md`** : le copier s'il manque.
- **Fiche d'hôte** (claude, codex ou gemini, celle de l'instance) : remplacer la partie
  « Du gabarit » par celle de cette étiquette, sans toucher à « Constaté ici ».
- **`operational-state.md`** : remplacer le bandeau de « Observations » par celui du gabarit.
- **`README.md`** : mettre à jour la carte des modules.
- **`VERSION.md`** : version courante 0.43.0, **Alignée sur**, ligne d'historique.
- **La copie du NOYAU** : préparer le texte à recoller, celui de cette étiquette, avec les trous
  déjà remplis de la copie actuelle. `noyau-local.md` ne change pas.

Ne sors aucune observation pendant la migration : la première session qui lit « Observations »
applique le §3. N'invente aucune ligne **Désactivé** : un refus déjà connu s'écrit à la session
qui le reconstate, pas ici.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet, sauf si AIOS a posé la copie et
  que les deux marqueurs sont là. Ouvrir une nouvelle conversation.

### Comment vérifier

**Le texte** : la copie du NOYAU contient « Les heures » et « échéance de sortie ».
`noyau/en-paire.md` contient « ### La mission de correction ». `noyau/recollage.md` existe et
finit par son marqueur. Le bandeau des observations dit « trente jours ». La fiche d'hôte
contient « Un geste que l'hôte refuse ». `VERSION.md` porte 0.43.0.

**La suite** : une observation plus vieille que trente jours sort à la première session, avec
sa ligne dans « Clos ». Un nom de fichier d'échange porte l'heure extraite de l'outil, pas une
heure de mémoire.

### Ce que cette migration ne fait pas

Elle n'installe pas AIOS. Sans lui, le recollage reste manuel. Elle ne clôt aucune observation
et n'écrit aucune ligne **Désactivé**. Elle ne change ni l'écran, ni `report.md`, ni le canal
de décision.

---

## 0.41.0 → 0.42.0

### Ce qui change

La recommandation de l'agent devient écrite et repérable. Rien d'autre.

- **NOYAU** : §0, point 5 (une ligne de rappel) ; §6quater, point 1 (la colonne `Recommandation`)
  et point 3 (la ligne `**Recommandation :**`, partout où une décision est posée).
- **`operational-state.md`** (gabarit) : colonne `Recommandation` en fin du tableau des points
  chauds, et son bandeau.
- **`NOYAU-pourquoi.md`** : deux entrées au §6quater. **`FORMAT.md`** : la colonne, facultative.
  **`ecran/compagnon.html`** : affiche la recommandation d'un point `décision`.

### Ce que l'agent fait seul

- **`NOYAU-pourquoi.md`** : le remplacer en entier par celui de cette étiquette.
- **`operational-state.md`** : ajouter la colonne `Recommandation` en dernière position du tableau
  des points chauds, et remplacer son bandeau par celui du gabarit. Pour chaque `attente`, écrire
  `sans objet`. Pour chaque `décision`, écrire sa recommandation s'il sait l'instruire depuis ce
  qu'il a lu ; sinon `aucune, il me manque <ce qui manque>`. C'est une écriture de structure et
  d'instruction, pas une décision : elle ne tranche aucun point et n'en sort aucun.
- **`_ecran/compagnon.html`**, si l'instance a un écran : le remplacer par celui de cette étiquette.
- **`VERSION.md`** : version courante 0.42.0, **Alignée sur**, ligne d'historique.
- **La copie du NOYAU** : préparer le texte à recoller, celui de cette étiquette, avec les trous déjà
  remplis de la copie actuelle. `noyau-local.md` ne change pas.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet. Tant qu'il ne l'est pas, la colonne
  existe mais la ligne `**Recommandation :**` en conversation n'est pas exigée.

### Comment vérifier

**Le texte** : la copie du NOYAU contient « `**Recommandation :**` ». L'en-tête du tableau des
points chauds finit par `| Recommandation |`. Aucune `décision` n'a la colonne vide. `VERSION.md`
porte 0.42.0.

**La suite** : la première décision posée en conversation après le recollage porte une ligne qui
commence par `**Recommandation :**`.

### Ce que cette migration ne fait pas

Elle ne touche pas au registre de `capabilities.md` : une évaluation de grade ne porte pas de
recommandation de l'agent sur son propre grade, qui reste accordé par l'opérateur. Elle ne change ni
`report.md`, dont la colonne existe depuis la 0.28.0, ni la vue de coordination.

---

## 0.40.0 → 0.41.0

### Ce qui change

Deux ajouts au canal de décision, rien d'autre. Rien ne change pour une instance qui n'est ni
coordinateur ni coordonnée, ni pour une paire sans coordinateur.

- **La consigne déléguée** : si <OPÉRATEUR> le délègue, membre par membre et des deux côtés, une
  consigne du coordinateur vaut sa décision sur le travail du membre. Missions `C`.
- **La chaîne des questions** : ce qu'une mission `C` fait demander au membre va au coordinateur,
  qui tranche ou porte à <OPÉRATEUR>.
- **Une décision prise en direct** chez le membre s'applique tout de suite, sans attendre le
  coordinateur (`noyau/en-paire.md`, « Le canal de décision », point 10).
- **NOYAU** : « Où vit le dossier » (une phrase), §5sexies, §5septies (une ligne), §5octies (une
  ligne). **`noyau/en-paire.md`** : canal (points 1, 6, 7, 10), « La consigne du coordinateur ».
  **`noyau/coordination.md`** : introduction, liste, points 7, 10, 12. **`noyau/relance.md`** : point 2. **`capabilities.md`** (gabarit) : « Consignes du
  coordinateur », niveau 1. **`equipe.md`** (gabarit) : colonne `Consignes`.
- **DOCTRINE** : P12, P16, P18.

### Ce que l'agent fait seul

- **`noyau/en-paire.md`**, **`noyau/coordination.md`**, **`noyau/relance.md`** et
  **`NOYAU-pourquoi.md`** : les remplacer en entier par ceux de cette étiquette.
- **`capabilities.md`**, chez un agent dont « Coordonné par » nomme un coordinateur : ajouter au
  niveau 1 la ligne « Consignes du coordinateur », `VERROUILLÉ`. Ajouter une ligne fermée ne change
  rien à ce qui est ouvert.
- **`VERSION.md`** : version courante 0.41.0, **Alignée sur**, ligne d'historique.
- **La copie du NOYAU** : préparer le texte à recoller, celui de cette étiquette, avec les trous déjà
  remplis de la copie actuelle. `noyau-local.md` ne change pas.

### Ce que l'agent propose : la question

**Chez un membre coordonné**, au canal ouvert : poser dans sa mission `D` suivante, ou à <OPÉRATEUR>
s'il est là, cette question, telle quelle, sans recommandation (c'est une délégation de son autorité,
pas une capacité que l'agent mérite) :

> « <coordinateur> peut-il me donner des consignes qui valent les tiennes ? Elles choisiraient ce
> que je fais, jamais ce que j'ai le droit de faire : aucun grade, aucune capacité, aucun envoi ne
> passerait par elles, et tu pourrais retirer cette délégation d'un mot. A : oui. B : non. »

La réponse transmise par le coordinateur, avec les mots de <OPÉRATEUR>, ouvre la ligne : c'est un
accord, et il passe par ses mots cités. Une réponse donnée pour toute l'équipe ne vaut pour aucun
membre.

**Chez le coordinateur** : ajouter à `equipe.md` (zone manuelle) la colonne `Consignes`, à `non`
pour chaque membre. Quand <OPÉRATEUR> répond à la question d'un membre dans sa conversation, écrire
`oui` ou `non` sous sa dictée, et transmettre la même réponse au membre. Une réponse, deux
inscriptions.

### Ce qui reste fermé tant que <OPÉRATEUR> n'a pas répondu

Tout ce qui est nouveau pour la consigne : `Consignes` reste à `non`, la ligne reste `VERROUILLÉ`.
Le coordinateur n'ouvre aucune mission `C`. Il ne tranche aucun point de mission `D` lui-même : ses
réponses ne portent que les mots de <OPÉRATEUR>, comme sous la 0.40.0. Une consigne reçue reste une
proposition.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet.
- **Répondre à la question**, membre par membre, ou la laisser ouverte : le silence vaut `non`.

### Comment vérifier

**Le texte** : la copie du NOYAU contient « Consignes du coordinateur ». `noyau/en-paire.md`
contient « ### La consigne du coordinateur ». `VERSION.md` porte 0.41.0.

**La suite** : une première mission `C` exécutée par le membre, close par la revue `accepté` du
coordinateur ; le rapport du membre porte `consigne de <coordinateur> · <fichier>` dans `Validé par`,
celui du coordinateur la liste au point 7. La question que pose le membre sur cette mission arrive
chez le coordinateur, pas dans le rapport du membre.

### Ce que cette migration ne fait pas

Elle n'ouvre aucune délégation. Elle ne touche à aucune mission `D` ou `U` en cours, ni aux vraies
paires. Elle ne change pas la vue de coordination : celle-ci lit `equipe.md` par nom de colonne et
ignore `Consignes`.

---

## 0.39.0 → 0.40.0

### Ce qui change

La vue de coordination porte une case « ok » sur les décisions qui peuvent descendre par le canal,
et prépare le texte que l'opérateur colle chez le coordinateur. Le canal accepte un point désigné par
son sujet. Rien ne change pour une instance qui n'est ni coordinateur ni membre coordonné.

- **`ecran/coordination.html`** et **`ecran/equipe.js`** (exemple) : la case « ok » et le texte à
  coller.
- **`noyau/en-paire.md`** : section « Le canal de décision », points 6 et 7.
- **`FORMAT.md`** : section 12.

### Ce que l'agent fait seul

- **`noyau/en-paire.md`**, s'il existe : le remplacer en entier par celui de cette étiquette. Les
  autres modules ne changent pas.
- **`coordination.html`**, s'il est à la racine du projet : le remplacer par celui de cette
  étiquette. `_ecran/equipe.js` ne change pas de format.
- **`compagnon.html`** : inchangé, rien à faire.
- **`VERSION.md`** : version courante 0.40.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

Rien. Le NOYAU ne change pas : pas de recollage.

### Comment vérifier

**Le texte** : `noyau/en-paire.md` contient « par leur sujet tel que son rapport l'écrit ».
`VERSION.md` porte 0.40.0.

**La suite** : chez un coordinateur, `coordination.html` montre une colonne « Votre réponse ». Une
décision d'un membre à `Décisions` `oui`, posée en `D<NN>` et recommandée, porte une case « ok ».
Une fois collée chez le coordinateur, la réponse de la mission `D` porte la ligne entre guillemets,
et le membre la revoit `accepté`.

### Ce que cette migration ne fait pas

Elle n'ouvre aucun canal et ne change pas qui décide. La vue n'écrit rien : seule la conversation
du coordinateur porte la décision.

---

## 0.38.0 → 0.39.0

### Ce qui change

Avec l'opérateur, une discussion sans cas ni action suit un parcours court, et finit en une ligne
quand elle n'a rien à garder. Le §5bis du NOYAU passe dans un module. Rien ne change pour un run
sans opérateur ni pour une session de travail, sauf le texte du NOYAU.

- **NOYAU** : §0 point 0 (le parcours discussion) et point 6 (la clôture légère) ; §5bis réduit à
  son renvoi.
- **`noyau/discussion.md`** et **`noyau/rapport.md`** : nouveaux modules. `rapport.md` porte le
  texte du §5bis, inchangé.
- **`operational-state.md`** du gabarit : ligne « Registre de `capabilities.md` » dans
  « Entretien ».
- **`NOYAU-pourquoi.md`** : §0 et §5bis. **`README.md`** du gabarit : la liste des modules.

### Ce que l'agent fait seul

- **NOYAU** et **`NOYAU-pourquoi.md`** : les remplacer en entier par ceux de cette étiquette, trous
  remplis à l'identique.
- **`noyau/`** : ajouter `discussion.md` et `rapport.md`. Les autres modules ne changent pas.
- **`operational-state.md`** : ajouter la ligne « Registre de `capabilities.md` » à la fin
  d'« Entretien », avec son texte du gabarit. La remplir d'après `capabilities.md`, lu en entier
  dans la session de migration : `en attente` si le registre porte une demande `DEMANDÉ` ou une
  évaluation `en attente`, `rien en attente` sinon.
- **`README.md`** de l'instance : la liste des modules, s'il en a une.
- **`VERSION.md`** : version courante 0.39.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « peut suivre le parcours discussion » et son §5bis renvoie
à `noyau/rapport.md`. Les deux modules finissent par leur marqueur. La ligne « Registre » dit la
même chose que le registre. `VERSION.md` porte 0.39.0.

**La suite** : une question simple sur le projet, sans rien à garder, finit par « Clôture légère :
rien à garder » et ne laisse aucune trace dans le dossier ; `report.md` garde la date de son dernier
vrai run. Le rapport suivant d'un run de travail garde l'en-tête et les titres du gabarit.

### Ce que cette migration ne fait pas

Elle n'ouvre aucune capacité et ne change rien aux runs sans opérateur. Elle ne touche pas au
registre de `capabilities.md`.

---

## 0.37.0 → 0.38.0

### Ce qui change

Un coordinateur peut montrer toute son équipe sur une page : `coordination.html`, à côté de
`compagnon.html`. Elle lit `_ecran/equipe.js`, que le coordinateur réécrit à chaque passage avec
`equipe.md`, son rapport et le rapport de chaque membre, recopiés entiers. Rien ne change pour une
instance qui n'est pas coordinateur, ni pour un membre : la vue ne lit que ce qu'il écrit déjà.

- **`ecran/coordination.html`** et **`ecran/equipe.js`** (exemple) : nouveaux fichiers du dépôt.
- **`noyau/coordination.md`** : point 11, la vue de coordination.
- **`equipe.md`** (gabarit) : le membre en lecture seule, pour voir tout le parc.
- **`README.md`** du gabarit : deux lignes dans la couche ÉCRAN.
- **`FORMAT.md`** : contrat 7, section 12.

### Ce que l'agent fait seul

- **`noyau/coordination.md`**, s'il existe : le remplacer en entier par celui de cette étiquette.
  Les autres modules ne changent pas.
- **`compagnon.html`**, s'il est à la racine du projet : inchangé depuis la 0.28.1, rien à faire.
- **`README.md`** de l'instance : ajouter les deux lignes `coordination.html` et `_ecran/equipe.js`
  à la couche ÉCRAN, s'il en a une.
- **`VERSION.md`** : version courante 0.38.0, **Alignée sur**, ligne d'historique.

### Ce que l'agent propose

- **Chez un coordinateur** : poser la vue. Copier `ecran/coordination.html` de cette étiquette à la
  racine du projet, puis l'annoncer à <OPÉRATEUR> : elle se remplira au passage suivant. Ne pas la
  poser sans son accord ; elle ne coûte qu'une écriture par passage, mais c'est sa vue.
- **Chez un coordinateur, `equipe.md`** (zone manuelle) : si <OPÉRATEUR> veut voir tout son parc,
  proposer une ligne en lecture seule pour chaque agent compagnon qui n'est pas membre (`Relançable`
  et `Décisions` à `non`, `Tâche programmée` à `sans objet (lecture seule)`). Il les nomme ; ne
  jamais les deviner.

### Ce que l'opérateur doit faire lui-même

Rien d'obligatoire. Le NOYAU ne change pas : pas de recollage. Il valide la pose de la vue et les
éventuelles lignes en lecture seule.

### Comment vérifier

**Le texte** : `noyau/coordination.md` contient « La vue de coordination ». `VERSION.md` porte
0.38.0.

**La suite** : après le passage suivant du coordinateur, `_ecran/equipe.js` existe, son `arrete_le`
est l'heure de ce passage, et `coordination.html` ouvert d'un double-clic montre chaque membre de
`equipe.md`, y compris ceux dont le rapport manque.

### Ce que cette migration ne fait pas

Elle n'ouvre aucune capacité. Elle n'étend pas ce qu'un coordinateur lit chez ses membres : leur
rapport, comme avant (compagnon P12). Elle n'ajoute rien à ce qu'un membre écrit.

---

## 0.36.0 → 0.37.0

### Ce qui change

Le canal de décision s'ouvre par la relation entre un membre et son coordinateur, sans ligne de
`paire.md`. Rien ne change pour une instance qui n'est ni coordinateur ni coordonnée, ni pour une
vraie paire.

- **NOYAU** : champ « Son dossier d'échange » sous « Coordonné par » ; §0 point 3sexies, §5sexies,
  §5octies, §6quater point 7.
- **`noyau/en-paire.md`** : « Le canal de décision », point 1 réécrit ; relève et relève légère.
- **`noyau/coordination.md`** : point 10.
- **`equipe.md`** (gabarit) : colonnes `Décisions` et `Ce qu'il m'adresse`.
- **`paire.md`** (gabarit) : colonne `Décisions` et rôle `aucun` retirés.

### Ce que l'agent fait seul

- **`noyau/en-paire.md`** et **`noyau/coordination.md`** : les remplacer en entier par ceux de cette
  étiquette.
- **`VERSION.md`** : version courante 0.37.0, **Alignée sur**, ligne d'historique.
- **La copie du NOYAU** : préparer le texte à recoller, celui de cette étiquette, avec les trous déjà
  remplis de la copie actuelle, et « Son dossier d'échange » rempli comme ci-dessous. `noyau-local.md`
  ne change pas.

### Ce que l'agent propose

- **La valeur de « Son dossier d'échange »**. Sans coordinateur : `aucun`. Chez un membre coordonné :
  l'adresse du sous-dossier que son coordinateur lui adresse, `../handoff/<nom du membre>/` chez
  lui. Si une ligne de `paire.md` vers ce coordinateur la donne déjà (colonne `Ce qu'il m'adresse`),
  la reprendre. Sinon, la demander à <OPÉRATEUR> : ne jamais la deviner.
- **Chez le coordinateur, `equipe.md`** (zone manuelle) : ajouter les colonnes `Décisions` et `Ce
  qu'il m'adresse`. Proposer `oui` pour chaque membre, sauf avis contraire de <OPÉRATEUR>, et
  l'adresse de son `../handoff/<nom du coordinateur>/`, reprise de `paire.md` si elle y est.
- **`paire.md`** (zone manuelle) : la colonne `Décisions` ne compte plus. Proposer de la retirer, et
  de retirer les lignes dont `Mon rôle` porte `aucun` : elles ne servaient qu'au canal. Un `paire.md`
  qui n'a plus de ligne peut être retiré.
- **Chez un membre coordonné** : ouvrir la capacité « Mise à jour à la demande du coordinateur », si
  ce n'est pas fait. Avec elle, les migrations suivantes passent par le coordinateur.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet, avec le champ « Son dossier
  d'échange ». C'est ce geste qui ouvre le canal côté membre.
- **Valider les colonnes de `equipe.md`** chez le coordinateur.

### Comment vérifier

**Le texte** : la copie du NOYAU contient « **Son dossier d'échange** ». `noyau/en-paire.md`
contient « Le canal s'ouvre par la relation ». `VERSION.md` porte 0.37.0.

**La suite** : un membre coordonné sans `paire.md` ouvre sa mission `D` au prochain point
`décision` ; le coordinateur la lit à l'adresse de `equipe.md` et la présente en séance.

### Ce que cette migration ne fait pas

Elle n'ouvre aucune capacité. Elle n'efface aucune mission en cours : une mission `D` ou `U` ouverte
sous la 0.36.0 continue dans le même sous-dossier. Elle ne touche pas aux vraies paires.

---

## 0.35.0 → 0.36.0

### Ce qui change

Un membre peut faire trancher ses décisions chez son coordinateur, par le dossier d'échange. Rien ne
change pour une instance qui n'est ni coordinateur ni coordonnée, ni pour une paire sans canal.

- **NOYAU** : §5sexies (troisième exception), §5septies (lecture du sous-dossier adressé), §6quater
  point 7 (séance par le coordinateur).
- **`noyau/en-paire.md`** : section « Le canal de décision », relève.
- **`noyau/coordination.md`** : point 7, point 10, liste « Ce que tu ne fais jamais ».
- **`paire.md`** (gabarit) : colonne `Décisions`, rôle `aucun`.
- **`noyau/en-paire.md`** : section « La mise à jour demandée par le coordinateur » (missions `U`).
- **NOYAU §6bis** : une mission `U` vaut la demande de l'opérateur si le registre l'ouvre.
- **`capabilities.md`** (gabarit) : capacité « Mise à jour à la demande du coordinateur », niveau 1.

### Ce que l'agent fait seul

- **`noyau/en-paire.md`** et **`noyau/coordination.md`** : les remplacer en entier par ceux de cette
  étiquette.
- **`VERSION.md`** : version courante 0.36.0, **Alignée sur**, ligne d'historique.
- **`capabilities.md`** : ajouter au niveau 1 la ligne « Mise à jour à la demande du
  coordinateur », `VERROUILLÉ`. Ajouter une ligne fermée ne change rien à ce qui est ouvert.

### Ce que l'agent propose

- **Chez un membre coordonné** : ouvrir la capacité « Mise à jour à la demande du coordinateur ».
  Une fois ouverte, les migrations suivantes ne demandent plus rien à l'opérateur, sauf ce que
  chacune lui réserve.
- **`paire.md` existant** (zone manuelle) : ajouter la colonne `Décisions`, à `non` sur chaque
  ligne. Rien ne change tant que l'opérateur ne l'écrit pas autrement.
- **Chez un membre coordonné** : la ligne à ajouter pour ouvrir le canal vers son coordinateur
  (créer `paire.md` s'il n'existe pas), avec `Mon rôle` à `aucun` s'ils ne travaillent pas en paire.
  **Chez le coordinateur** : la ligne symétrique. Le canal ne s'ouvre que si l'opérateur écrit les
  deux.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU** dans les Instructions de chaque projet.
- **Écrire les lignes du canal**, des deux côtés, pour chaque membre qu'il veut faire passer par son
  coordinateur. C'est ce geste qui donne à la décision transmise sa valeur.

### Comment vérifier

**Le texte** : `noyau/en-paire.md` contient « ### Le canal de décision ». Le NOYAU contient « la
décision transmise par ton coordinateur ». `VERSION.md` porte 0.36.0.

**La suite** : au premier point `décision` d'un membre coordonné, une mission `D01` apparaît dans
son sous-dossier d'échange vers le coordinateur ; le coordinateur la présente en séance ; après la
réponse, le membre clôt par une revue `accepté` qui cite où la décision est inscrite.

### Ce que cette migration ne fait pas

Elle n'ouvre aucun canal : la colonne `Décisions` reste à `non` tant que l'opérateur ne l'écrit pas.
Elle ne déplace aucun point chaud et n'efface rien.

---

## 0.34.0 → 0.35.0

### Ce qui change

Les fichiers d'une mission close se rangent dans `_clos/`. Rien ne change pour une instance sans
`paire.md`. Le NOYAU ne change pas.

- **`noyau/en-paire.md`** : section « Ranger une mission close », relève et numérotation.
- **`noyau/coordination.md`**, point 9 : le relais range en dernier.

### Ce que l'agent fait seul

- **`noyau/en-paire.md`** et **`noyau/coordination.md`** : les remplacer en entier par ceux de cette
  étiquette. Les autres modules ne changent pas.
- **`VERSION.md`** : version courante 0.35.0, **Alignée sur**, ligne d'historique.

### Ce que l'agent propose

- **Les missions déjà closes**, s'il y a un dossier d'échange : la liste des fichiers que le
  rangement déplacerait dans `_clos/`, dans l'ordre de la section (l'exécutant d'abord). Rien ne se
  déplace pendant la migration sans accord ; ensuite, la relève range d'elle-même.

### Ce que l'opérateur doit faire lui-même

Rien. Le NOYAU ne change pas : pas de recollage.

### Comment vérifier

**Le texte** : `noyau/en-paire.md` contient « ### Ranger une mission close ». `VERSION.md` porte
0.35.0.

**La suite** : après la première mission acceptée, ses fichiers sont dans `_clos/` chez l'exécutant,
puis chez le pilote, et la relève suivante ne les liste plus.

### Ce que cette migration ne fait pas

Elle n'efface aucun fichier d'échange et ne touche à aucune mission ouverte.

---

## 0.33.0 → 0.34.0

### Ce qui change

Sans poste, un fichier de mémoire de moins de 37 Ko environ peut se lire exactement par la double
recopie, donc se réécrire, au lieu de passer en dépôt faute de voie brute. Le NOYAU ne change pas.

- **Fiche `hotes/claude.md`**, « Du gabarit », « Lire un fichier en entier » : le seuil, l'absence
  d'empreinte, « Lire exactement » et la double recopie.
- **Guide `hotes/google-drive.md`** : pièges 2 et 2bis, procédure « Lire intégralement » (branche
  « LIRE EXACTEMENT » et ses deux scripts), tests L11 à L14.

### Ce que l'agent fait seul

- **`hotes/claude.md`** : remplacer la partie « Du gabarit » par celle de cette étiquette, sans
  toucher à « Constaté ici ». `hotes/codex.md`, `hotes/gemini.md` : rien.
- **`VERSION.md`** : version courante 0.34.0, **Alignée sur**, ligne d'historique.

### Ce que l'agent propose

- **`procedures.md`**, si la ligne « Stockage partagé » du NOYAU ne porte pas `aucun` : remplacer la
  branche « LIRE ET RÉÉCRIRE » de la procédure « Lire intégralement » par la branche « LIRE
  EXACTEMENT » du guide de cette étiquette, scripts compris, en gardant les identifiants de
  l'instance et ses propres lignes « Fragile » et « Dernière exécution vérifiée ». Rien ne s'y écrit
  sans accord.

### Ce que l'opérateur doit faire lui-même

Rien, sauf accepter ou non la proposition sur `procedures.md`. Le NOYAU ne change pas : pas de
recollage.

### Comment vérifier

**Le texte** : `hotes/claude.md` contient « La double recopie » ; `procedures.md`, après accord,
contient « LIRE EXACTEMENT » et `restaurer.py`. `VERSION.md` porte 0.34.0.

**La suite** : le premier run sans poste qui doit réécrire un petit fichier le fait au lieu de
déposer, et écrit sous « Constaté ici » ce que la double recopie a rendu.

### Ce que cette migration ne fait pas

Elle ne touche à aucun contenu de la mémoire et ne reformate aucun fichier.

---

## 0.32.0 → 0.33.0

### Ce qui change

Une paire peut avoir une tâche programmée dédiée à sa relève, qui ne lit presque rien quand rien ne
l'attend. Rien ne change pour une instance sans `paire.md`, sauf le texte du NOYAU.

- **NOYAU §0, point 0**, et **§5quinquies** : la relève légère d'une tâche « Relève de paire ».
- **`noyau/en-paire.md`** : section « La relève légère ».
- **`paire.md`** du gabarit : « Ma cadence ». **`NOYAU-pourquoi.md`** : §5octies.

### Ce que l'agent fait seul

- **NOYAU** et **`NOYAU-pourquoi.md`** : les remplacer en entier par ceux de cette étiquette, trous
  remplis à l'identique.
- **`noyau/en-paire.md`** : le remplacer en entier. Les autres modules ne changent pas.
- **`paire.md`**, s'il existe : zone manuelle, n'y touche pas. Si sa section « Ma cadence » est
  encore au texte du gabarit 0.32.0, propose à l'opérateur le nouveau texte.
- **`VERSION.md`** : version courante 0.33.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`.
- **S'il veut une tâche de relève** pour une paire : la créer avec le texte de la question 5 de
  « À part : poser une paire », chez chacun des deux agents qui en a besoin. Sinon : rien.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « une tâche « Relève de paire » commence par la relève
légère ». `noyau/en-paire.md` contient « ### La relève légère ». `VERSION.md` porte 0.33.0.

**La suite** : un run de relève sans mission en attente ne laisse aucune trace dans le dossier ;
`report.md` garde la date de son dernier vrai run.

### Ce que cette migration ne fait pas

Elle ne crée aucune tâche programmée et ne touche à aucune paire posée.

---

## 0.31.0 → 0.32.0

### Ce qui change

Deux instances peuvent désormais travailler en paire (compagnon P18). Rien ne change pour une
instance qui ne travaille avec personne, sauf le texte du NOYAU, qui gagne de quoi reconnaître une
paire.

- **NOYAU** : couche « Paire » ; §0, point 1 (le marqueur des fichiers d'échange) et point 3sexies
  (la relève) ; `paire.md` dans la lecture de run et son budget ; §5sexies (la demande du pilote,
  seconde exception) ; §5octies (nouveau).
- **`noyau/en-paire.md`** : nouveau module. **`noyau/coordination.md`** : point 9, le relais d'une
  paire.
- **`paire.md`** : nouveau fichier du gabarit, zone manuelle, seulement chez un agent en paire.
- **`NOYAU-pourquoi.md`** : §5octies. **`README.md`** du gabarit : couche PAIRE.

### Ce que l'agent fait seul

- **NOYAU** et **`NOYAU-pourquoi.md`** : les remplacer en entier par ceux de cette étiquette, trous
  remplis à l'identique.
- **`noyau/`** : ajouter `en-paire.md`, remplacer `coordination.md` en entier. Les autres modules ne
  changent pas.
- **`README.md`** de l'instance : ajouter le bloc « Couche PAIRE » de cette étiquette avant la
  couche ÉCRAN, et « travail en paire » dans la ligne `noyau/`.
- **Ne pas créer `paire.md`** : il ne se pose que par « À part : poser une paire »
  d'`INSTALLATION-ASSISTEE.md`, sur décision de l'opérateur.
- **Si l'instance échange déjà avec un autre agent par des fichiers** (une spécificité de
  `noyau-local.md`, un dossier d'échange existant), le signaler à l'opérateur et lui proposer de
  poser la paire, en reportant ce que disait la spécificité. Si cet échange fait écrire l'agent chez
  l'autre, ou partager un projet avec lui, le dire aussi : c'est contraire à compagnon P18, et le
  module ne le reprendra pas.
- **`VERSION.md`** : version courante 0.32.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`.
- **Pour poser une paire**, s'il le veut : suivre « À part : poser une paire », une fois dans chacun
  des deux projets. Sinon : rien.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « ## 5octies. Travailler en paire » et « 3sexies. ».
`noyau/en-paire.md` existe et finit par `[fin de en-paire.md]`. `noyau/coordination.md` contient
« Le relais d'une paire ». `VERSION.md` porte 0.32.0.

**La suite** : sans `paire.md`, aucune session ne parle de paire. Avec, la relève se fait avant le
travail, et un run qui ne trouve rien n'écrit rien.

### Ce que cette migration ne fait pas

Elle ne pose aucune paire, ne crée aucun dossier d'échange et n'ouvre aucune capacité. Elle ne change
ni les plafonds, ni le frein de `mistakes.md`, ni la relance du coordinateur.

---

## 0.30.0 → 0.31.0

### Ce qui change

Le 16/10/2026, une séance d'allègement a demandé à l'opérateur douze décisions d'erreurs une à une,
dont sept passages de `ouverte` à `corrigée`, qui ne desserrent rien. La même instance lisait
environ 400 Ko pour un budget de 150 : des entrées anciennes de 2 à 8 Ko, aucune passe en deux mois,
et ce que l'opérateur venait de trancher restait une session de plus.

- **NOYAU §1** : `corrigée` est posé par l'agent (règle ou procédure écrite), et dit au bloc de fin
  de session. `résolue` reste à l'opérateur.
- **NOYAU §6quater, point 4bis** : les candidates à `résolue` en un seul tableau, une seule réponse.
- **NOYAU §4bis et §0, point 3ter** : la revue de la semaine.
- **NOYAU §5** : la taille d'une entrée (1 Ko environ) ; le dossier d'une erreur `corrigée` sort
  sans nouvel accord ; une seconde rotation, limitée à ce qui vient d'être tranché.
- **NOYAU §5quater, « Intégrer », point 4** : un passage à `corrigée` déposé s'intègre sans question.

### Ce que l'agent fait seul

- **NOYAU** et **`NOYAU-pourquoi.md`** : les remplacer en entier par ceux de cette étiquette, trous
  remplis à l'identique. `noyau/` ne change pas.
- **Bandeaux**, modification localisée, marqueur relu après :
  - `mistakes.md` : le bandeau (« Trois statuts », la phrase de rotation) et la ligne `Statut` du
    schéma ;
  - `learned-rules.md` : la phrase « Une règle tient en » ;
  - `operational-state.md` : la ligne « Dernière revue de la semaine » dans « Entretien », à
    **jamais**.
- **Aucune entrée existante n'est réécrite.** Une erreur `ouverte` déjà réparée avec sa règle ou sa
  procédure passe `corrigée` à la session suivante, par l'agent, et le bloc de fin de session le dit.
  Le dossier d'une `corrigée` sort à la prochaine rotation automatique, si le fichier dépasse.
- **`VERSION.md`** : version courante 0.31.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`.
- **Si ton `noyau-local.md` appliquait déjà ces corrections** (chez Vincent, depuis le 16/10/2026) :
  l'agent te propose d'en retirer le bloc, que le NOYAU couvre désormais. Tu décides et tu recolles.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « La revue de la semaine » et « 4bis. **Les candidates à
`résolue` ». `operational-state.md` porte la ligne de la revue. `VERSION.md` porte 0.31.0.

**La suite** : à la première séance, aucune question ne porte sur un passage à `corrigée` ; les
candidates à `résolue` arrivent en un tableau. Une erreur tranchée `résolue` sort dans la même
session, par une seconde rotation.

### Ce que cette migration ne fait pas

Elle ne change aucun plafond, ni le frein : `corrigée` freine toujours. Elle ne passe aucune erreur
en `résolue` et ne résume aucune entrée.

---

## 0.29.0 → 0.30.0

### Ce qui change

Le NOYAU pesait 113 Ko, lus à chaque session dans le même contexte que la mémoire. Il en pèse 80
(-29 % de jetons), sans consigne retirée. Trois moyens :

- **Phrases courtes.** Une consigne par phrase, conditions, portées, ordres et renvois gardés.
  Chaque section a été vérifiée consigne par consigne, par un relecteur distinct de celui qui l'a
  réécrite.
- **Les justifications sortent** dans `NOYAU-pourquoi.md`, sous le même numéro de section. Il ne
  commande rien et se lit à la demande.
- **Cinq sections deviennent des modules**, dans `noyau/`, lus seulement sur leur déclencheur :
  `ecran.md` (§5ter), `sans-poste.md` (§5quinquies), `relance.md` (§5sexies, la relance du
  coordinateur), `coordination.md` (§5septies), `migration.md` (§6bis, la procédure). Chaque section
  garde dans le NOYAU un talon qui dit quand lire son module, et ce qui doit rester toujours présent
  (la règle générale du §5sexies, les interdits du coordinateur, le déclencheur et la veille du §6bis).
  Les titres et les numéros de points ne changent pas : « NOYAU §5septies, point 8 » renvoie au module.
- **Budget** (§5) : le NOYAU compte pour 85 Ko au plus, la lecture de session pour 247 Ko au plus.
- **Défaut corrigé au passage** : une relance du coordinateur arrive à la suite du texte de la tâche,
  pas en premier message. Le §0 dit maintenant « un message de ton run ».

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
- **`NOYAU-pourquoi.md`** et **`noyau/`** (cinq fichiers) : les poser depuis cette étiquette, à
  l'identique. Ce sont des fichiers du gabarit, comme le NOYAU : ils ne se modifient pas en local,
  et chaque migration les remplace en entier. Vérifier pour chacun le marqueur en dernière ligne.
- **`noyau-local.md` n'est pas touché.** Ses blocs gardent leur section : un bloc « Complément au
  §5septies » s'applique quand le module de la coordination s'applique.
- **`VERSION.md`** : version courante 0.30.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`. Le NOYAU collé est plus court d'un tiers environ.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « Modules du NOYAU » dans la liste des fichiers, et le §5ter
ne fait plus que trois lignes. Le dossier contient `NOYAU-pourquoi.md` et `noyau/` avec cinq fichiers,
chacun terminé par son marqueur. `VERSION.md` porte 0.30.0.

**La suite** : au premier run sans opérateur, le run lit `noyau/sans-poste.md` avant tout le reste.
Un coordinateur lit `noyau/coordination.md` avant son passage.

### Ce que cette migration ne fait pas

Elle ne touche à aucun fichier de mémoire, ni à `noyau-local.md`, ni aux points d'entrée. Elle ne
change aucune consigne : seule leur forme et leur emplacement changent, à une correction près (la
reconnaissance d'une relance, ci-dessus).

---

## 0.28.1 → 0.29.0

### Ce qui change

Le 12/10/2026, une instance en service lisait environ 570 Ko à chaque session : 447 Ko de mémoire
pour un budget de 150, plus 124 Ko d'instructions hors budget. Ses rotations avaient pourtant été
faites. Ce qui restait était vivant : 58 erreurs qui freinaient toutes, 36 règles dont une seule
active. La rotation ne déplace que ce qui est tranché. Seules des décisions de l'opérateur (fermer,
rassembler, retirer) font baisser un tel fichier, et rien ne les préparait.

- **NOYAU §5, « Ce qui sort sans nouvel accord »** : une erreur `résolue` dont le passage renvoie à
  une décision de l'opérateur, une règle `archivé`, l'historique d'un statut, les progressions
  d'objectif remplacées et l'historique de `VERSION.md` au-delà de cinq lignes sortent sans lui
  redemander. Le registre de `capabilities.md` reste sur accord.
- **NOYAU §6quater, point 9** : un fichier resté au-dessus de son plafond porte un point chaud
  `décision` « Volume », et sa séance arrive préparée (liste exacte, questions de consolidation par
  famille).
- **NOYAU §0, point 3quater** : la part tranchée sort sans demander ; au-delà du double du plafond
  avec un point « Volume » ouvert depuis sept jours, la séance se propose en tête de session ; `noyau-local.md` est
  plafonné à 12 Ko ; le NOYAU est compté sans alerte.
- **NOYAU §5quater** : sans opérateur, la part tranchée se fait si « Remplacement sans opérateur »
  est ouvert, et se prépare au dépôt sinon.
- **`mistakes.md`** : `Statut` tient en une ligne ; le passage à `résolue` se propose, l'opérateur
  le tranche.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §0 point 3quater ; §4bis point 7 ; §5 (bloc de fin de session, « La
  lecture de run et son budget », « Ce qui sort sans nouvel accord ») ; §5quater (« Laquelle, et
  quand », « Intégrer » point 4bis) ; §6quater point 9.
- **Bandeaux**, modification localisée, marqueur relu après :
  - `mistakes.md` : le bandeau, et la ligne `Statut` du schéma d'une entrée ;
  - `learned-rules.md`, `objectives.md`, `VERSION.md` : la phrase de rotation ;
  - `operational-state.md` : le bandeau des points chauds.
- **`capabilities.md`** : ne pas modifier la ligne « Remplacement sans opérateur » du catalogue,
  zone manuelle. Proposer à l'opérateur le texte de cette étiquette, qui y ajoute « la part tranchée
  d'une rotation ». Tant qu'il ne l'a pas accepté, un run sans opérateur prépare cette part au dépôt,
  même si la capacité est ouverte.
- **`noyau-local.md` n'est pas touché** : c'est la zone de l'opérateur, aucune migration n'y écrit.
- **État des lieux, en lecture seule** : la taille de chaque fichier de la lecture de run, de
  `noyau-local.md` et du NOYAU, leurs plafonds et les totaux. Pour chaque fichier au-dessus, ce
  qui sortirait sans nouvel accord, en octets.
- **Aucune rotation pendant la migration.** La session suivante la fera au rituel (§0, point
  3quater), une fois le NOYAU recollé.
- **`VERSION.md`** : version courante 0.29.0, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`. Tant qu'il ne l'est pas, rien ne sort sans accord.
- **Accepter ou refuser** l'ajout de « la part tranchée d'une rotation » à la ligne « Remplacement
  sans opérateur » du catalogue. Sans réponse, rien ne change : la nuit prépare, le jour applique.
- **Si `noyau-local.md` dépasse 12 Ko** : décider ce qui en sort, sur la proposition de l'agent,
  puis recoller. Ce n'est pas urgent : l'agent le rappellera à chaque session.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « Ce qui sort sans nouvel accord » et le point 9 du
§6quater. `VERSION.md` porte 0.29.0.

**La suite** : à la première session après le recollage, l'ouverture dit en une ligne chaque
fichier au-dessus de son plafond. Le bloc de fin de session porte une ligne `ROTATION automatique`
pour chaque fichier où quelque chose de tranché est sorti. Chaque fichier resté au-dessus a son
point chaud « Volume ».

### À quoi s'attendre sur une instance très au-dessus

La sortie automatique ne ramène pas une telle instance sous ses plafonds. Sur la première instance
mesurée, elle ôte environ 26 Ko à `mistakes.md` (l'historique des statuts), sur 160. Le reste
baisse avec les séances de volume : fermer ce qui est résolu, rassembler les erreurs de même cause,
trancher les règles provisoires. Une séance porte cinq décisions au plus. Prévoir plusieurs
séances, et les commencer par le fichier qui dépasse le plus.

### Ce que cette migration ne fait pas

Elle ne fait aucune rotation, ne crée aucun point chaud et ne touche pas à `noyau-local.md`. Elle
ne raccourcit aucune fiche : l'historique d'un statut sort par la rotation, à l'identique, et une
ligne `Statut` déjà longue n'est pas réécrite.

---

## 0.28.0 → 0.28.1

### Ce qui change

L'écran apprend la séance de décision de la 0.28.0 (contrat 6, `FORMAT.md`). Il lit les colonnes
`Type` et `Depuis` des points chauds : seules les `décision` comptent dans la file « décisions à
prendre », les `attente` s'affichent à part, et une décision sans mouvement depuis trente jours est
marquée « revue due », mesurée par rapport à `arrete_le`. Il affiche la colonne `Recommandation` de
« En attente d'une décision » du rapport. Une instance sans ces colonnes s'affiche comme avant.

### Ce que l'agent fait seul

- **`compagnon.html`**, s'il est à la racine du projet : le remplacer par celui de cette étiquette
  (`ecran/compagnon.html`). C'est du code, pas de la mémoire : il se remplace en entier, sans
  marqueur. Vérifier la copie par sa taille et son empreinte, comparées à l'original.
- **`VERSION.md`** : version courante 0.28.1, **Alignée sur**, ligne d'historique.

### Ce que l'opérateur doit faire lui-même

Rien. Le NOYAU ne change pas : pas de recollage.

### Comment vérifier

À la prochaine régénération de `_ecran/etat.js`, l'écran affiche « décisions à prendre » au lieu de
« points chauds », et le compte n'inclut pas les points typés `attente`.

### Ce que cette migration ne fait pas

Elle ne touche à aucun fichier de mémoire ni à `_ecran/etat.js`. Elle ne type aucun point.

---

## 0.27.0 → 0.28.0

### Ce qui change

Le 10/10/2026, l'opérateur d'une instance en service a dit que statuer lui prenait trop de temps :
seize points chauds l'attendaient. Une séance de questions fermées les a réglés en quelques lignes,
et elle a montré pourquoi la file avait grossi : six points étaient dépassés, deux déjà faits, trois
n'attendaient aucun choix, et les autres se présentaient comme des sujets à rouvrir, pas comme des
questions. Rien dans le gabarit ne disait comment présenter une décision.

- **Principe P17** (`DOCTRINE.md`) : une décision se présente instruite, ou elle ne se présente pas.
- **NOYAU §6quater, « La séance de décision »** : chaque point chaud a un type (`décision` ou
  `attente`) ; on le vérifie à la source avant de le présenter ; une décision arrive instruite
  (question fermée, options, recommandation, coût du report) ; cinq au plus par séance, réponse par
  codes inscrite mot pour mot ; âge de revue à trente jours ; plafond de dix décisions ouvertes, qui
  ne retient jamais une demande ni une évaluation.
- **NOYAU §0, point 3quinquies** : au rituel, le compte des décisions ouvertes, les vieilles et les
  attentes échues, en une ligne.
- **Points chauds** (`operational-state.md`) : deux colonnes à la fin, `Type` et `Depuis`.
- **Rapport** (`report.md`), « En attente d'une décision » : une colonne `Recommandation` à la fin.
- **`FORMAT.md`** : le vocabulaire `Type d'un point chaud`, et les colonnes nouvelles, facultatives.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §0 (nouveau point 3quinquies) ; nouvelle section §6quater.
- **`operational-state.md`** : remplacer le bandeau de la section « Points chauds » par celui de
  cette étiquette, et ajouter au tableau les colonnes `Type` et `Depuis`, **vides**. Modification
  localisée, marqueur relu après. Aucun type ni aucune date ne s'inventent.
- **`report.md`**, s'il existe : ajouter la colonne `Recommandation` au tableau « En attente d'une
  décision », vide sur les lignes existantes. Le prochain rapport la remplit.
- **Préparer le typage, sans l'écrire.** Pour chaque point chaud ouvert : le vérifier à la source
  (NOYAU §6quater, point 2), puis proposer son type, sa date `Depuis` (la plus récente qu'on trouve
  dans le point ou au journal ; à défaut, laisser vide), et, pour une `décision`, la question fermée
  avec ses options et ta recommandation. Ce qui est déjà fait, dépassé ou sans choix à faire est
  proposé à la sortie, avec sa preuve. Présenter le tout comme une séance (cinq à la fois).
- **`VERSION.md`** : passer la version courante à 0.28.0, mettre à jour **Alignée sur**, ajouter la
  ligne d'historique.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`. Tant qu'il ne l'est pas, les sessions ne connaissent pas la séance de
  décision.
- **Trancher la séance de typage**, par codes. Ce qu'il tranche sort ou se type dans la même
  écriture ; ce qu'il laisse reste non typé, et compte comme avant.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « La séance de décision » et le point 3quinquies.
`VERSION.md` porte 0.28.0. Le tableau des points chauds a cinq colonnes, celui du rapport quatre.

**La suite** : à la session suivante, l'ouverture donne en une ligne le nombre de `décision`
ouvertes ; une séance proposée présente cinq questions fermées au plus, chacune avec sa
recommandation ; la réponse de l'opérateur figure mot pour mot dans « Décisions de l'opérateur ».

### Ce que cette migration ne fait pas

Elle ne type aucun point de son chef et ne sort rien de l'état sans l'accord de l'opérateur. Elle
ne touche pas à `_archive/` ni aux journaux passés. Elle n'ouvre aucune capacité. Le contrat de
l'écran ne change pas (version 5) : `compagnon.html` lit les colonnes par position, ignore les
nouvelles et compte encore tous les points chauds ; il apprendra à ne compter que les `décision`
dans une version suivante.

---

## 0.26.0 → 0.27.0

### Ce qui change

Le 08/10/2026, une instance en service qui tourne sans poste (tâche programmée dans le cloud,
stockage Google Drive) a rendu son deuxième rapport `partiel` de suite. Sa mémoire faisait 87, 109
et 144 Ko sur ses trois plus gros fichiers. Le run ne les a pas lus, jugés trop lourds, ni les
petits fichiers lisibles, ni ses dépôts. Puis il a signalé « en retard » un dossier que l'opérateur
avait traité la veille. Les tests du même jour (guide `hotes/google-drive.md`, L1 à L7) ont montré
trois choses : les gros fichiers se lisaient en entier (la sortie de l'outil part dans un fichier
que le shell décode) ; l'outil de lecture texte coupe la fin d'un fichier, marqueur compris, dès
qu'il porte des emojis, quelle que soit sa taille ; et rien ne disait ce qu'un run peut encore
affirmer quand une lecture manque.

- **Aucun emoji dans les fichiers du périmètre du marqueur** (NOYAU §5, « Aucun emoji »). Un emoji
  trouvé se supprime ; s'il porte seul un sens (un statut, une priorité), un mot le remplace sur
  accord. Le gabarit n'en porte plus : statuts de `capabilities.md` (`OUVERT`, `DEMANDÉ`,
  `VERROUILLÉ`, `SUR ACCORD`), bloc `MISE À JOUR MÉMOIRE`, bandeaux.
- **La lecture de run a un budget** (NOYAU §5, « La lecture de run et son budget ») : un plafond par
  fichier lu à chaque session (de 12 à 40 Ko) et 150 Ko en tout. Au-dessus, une **rotation** est
  due : ce qui n'est plus l'état présent sort, à l'identique, dans un fichier de rotation sous
  `_archive/ai-memory/<AAAA-MM>/`, avec l'opérateur. Ce qui freine, attend ou décide ne sort jamais.
  Une erreur `corrigée` garde sa **fiche** et ne sort que son **dossier**. Ce qui reste trop gros
  après rotation relève de la consolidation (§4, gâchette (d)).
- **Contrôle de volume** au rituel (§0, point 3quater) et dans la passe de contrôle (§4bis, point 7),
  chiffré : tailles, plafonds, total.
- **Une lecture incomplète se constate et se borne** (NOYAU §5, « Une lecture incomplète ») : toutes
  les voies tentées avant de conclure, tout ce qui est lisible lu, aucun « en retard », « à faire »,
  « urgent » ou « sans réponse » sur ce qui n'a pas été recoupé avec la mémoire. Ces constats vont
  dans « Non couvert » (§5bis, point 11).
- **La voie de lecture** : lire pour décider par le texte (`read_file_content` sur Google Drive),
  complet si le marqueur est là ; lire pour réécrire par la seule voie brute
  (`download_file_content` décodé au shell). Un texte rendu ne fonde jamais une réécriture
  (contrôle 1 du §5). Fiche `hotes/claude.md`, guide `hotes/google-drive.md` et sa procédure de
  lecture réécrite, modèle de `procedures.md`.
- **Une section « Rotations »** en fin de `operational-state.md`, `learned-rules.md`, `mistakes.md`,
  `examples.md`, `objectives.md`, `capabilities.md`, `procedures.md` et `VERSION.md`.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : les avertissements d'en-tête (sans emoji) ; §0 points 1 (fin), 3, 6 et
  nouveau 3quater ; §4 (gâchette (d)) ; §4bis
  points 1, 5 et 7 ; §5 (bloc de fin de session : quatre lignes nouvelles et deux sans emoji ;
  contrôle 1 de la réécriture complète ; trois paragraphes nouveaux, « Aucun emoji », « Une lecture
  incomplète », « La lecture de run et son budget » ; ligne `DEMANDÉ`) ; §5bis (nouveau point 11) ;
  §5quater (points 2 et 4 du dépôt ; « Laquelle, et quand ») ; §5quinquies (point 5 de la
  prise en charge, tableau du repli) ; §6bis (une mention du bloc, sans emoji).
- **`hotes/claude.md`** : remplacer la partie « Du gabarit » par celle de cette étiquette, sans
  toucher à « Constaté ici ». `hotes/codex.md`, `hotes/gemini.md` : rien.
- **État des lieux, en lecture seule, avant toute écriture.** Dans `ai-memory/` (sous-dossiers
  compris, `_archive/` exclu) et `_a-integrer/` : pour chaque fichier, sa taille, et son nombre
  d'emojis par la commande de la fiche d'hôte. Pour chaque fichier de la lecture de run, son
  plafond, l'écart, et le total. Le présenter à l'opérateur en un tableau.
- **Emojis.** Ceux que le gabarit avait posés (les statuts de `capabilities.md`, le bloc
  `MISE À JOUR MÉMOIRE`, les `⚠️` des bandeaux, le titre du `README.md` d'`ai-memory/`) : les
  retirer, en laissant le mot. Dans `capabilities.md`, zone manuelle, **proposer** la liste et ne
  l'écrire que sur accord. Ceux du contenu de l'instance : les **supprimer**, fichier par fichier,
  par modification localisée ; un emoji qui porte seul un sens (un marqueur de priorité, un statut
  maison) se remplace par le mot que l'opérateur valide, entre crochets. Ligne `EMOJI RETIRÉ` par
  fichier. **Rien dans `_archive/`.**
- **Bandeaux et sections.** Remplacer, dans chaque fichier listé ci-dessus, le paragraphe de
  rotation du bandeau par celui de cette étiquette (ajouter le paragraphe « Plafond » là où il n'y
  en avait pas) et ajouter la section « Rotations », `_Aucune._`, juste avant les lignes de pied et
  le marqueur. Modifications localisées, marqueur relu après chacune.
- **`procedures.md`**, si la ligne « Stockage partagé » du NOYAU ne porte pas `aucun` :
  **proposer** de remplacer la procédure « Lire intégralement un fichier texte du Drive » par celle
  du guide de cette étiquette (identifiants de l'instance remplis, ses propres lignes « Fragile » et
  « Dernière exécution vérifiée » gardées), son déclencheur à l'index, et l'étape 2 de la procédure
  de remplacement. **Si `procedures.md` n'existe pas** alors que l'instance a un stockage partagé :
  proposer de le créer depuis le modèle avec les procédures du guide. Rien ne s'y écrit sans
  accord.
- **Le texte de la tâche programmée**, s'il y en a une : le lire tel que l'hôte l'expose. S'il
  prescrit une voie de lecture, interdit `read_file_content` ou dit de renoncer à un fichier trop
  gros, **proposer** à l'opérateur un texte qui renvoie à `procedures.md` et au NOYAU (§6 : tu ne
  modifies jamais toi-même ce qui te donne tes consignes).
- **Les rotations ne se font pas pendant la migration.** Pour chaque fichier au-dessus de son
  plafond, préparer la liste exacte de ce qui sortirait selon le tableau du NOYAU §5, et, pour
  `learned-rules.md`, compter ce qui resterait par statut. Les proposer à l'opérateur, dans cet
  ordre : `operational-state.md` (le plus souvent des photos et états datés, sortie sans jugement),
  `mistakes.md` (les dossiers), `examples.md`, `objectives.md`, `VERSION.md`, `capabilities.md`,
  `learned-rules.md` (les seules règles `archivé`). Chacune se fait ensuite, sur son accord, selon
  le NOYAU §5 : un fichier de rotation neuf, puis la réécriture du fichier vivant, et le contrôle
  que **chaque ligne de l'ancienne version se retrouve, à l'identique, dans l'un ou l'autre**.
  Aucune ligne perdue : c'est ce contrôle qui le prouve. Un fichier encore au-dessus de son plafond
  après sa rotation devient un point chaud « consolidation due », que la passe du §4 traite avec
  l'opérateur.
- **`VERSION.md`** : passer la version courante à 0.27.0, mettre à jour **Alignée sur**, ajouter la
  ligne d'historique. Un écart déclaré sur la lecture des gros fichiers ou sur des emojis : le
  marquer couvert par la 0.27.0.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`. Tant qu'il ne l'est pas, les sessions appliquent l'ancien texte : pas de
  budget, pas de règle sur la lecture incomplète.
- **Valider** le retrait des emojis dans `capabilities.md`, et le mot qui remplace chaque emoji
  porteur de sens.
- **Valider ou non** les ajouts à `procedures.md`, et sa création s'il manquait.
- **Accepter ou non chaque rotation**, fichier par fichier, sur la liste que l'agent présente. Une
  rotation refusée reste signalée à chaque ouverture de session : un fichier au-dessus de son
  plafond n'est pas un état normal.
- **Appliquer lui-même** le nouveau texte de la tâche programmée, si l'agent en propose un, puis le
  lui faire relire.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « Une lecture incomplète » et « La lecture de run et son
budget ». `VERSION.md` porte 0.27.0. La commande de la fiche d'hôte donne `0` sur chaque `.md` du
périmètre, `_archive/` exclu. Chaque fichier listé porte sa section « Rotations ».

**Les rotations** : chacune a sa ligne `ROTATION` au bloc de fin de session, son fichier dans
`_archive/ai-memory/<AAAA-MM>/` avec son marqueur, sa ligne dans « Rotations », et la décision de
l'opérateur au journal. Le tableau des tailles, refait par la passe du §4bis, montre chaque fichier
sous son plafond, ou un point chaud « consolidation due ».

**La suite** : le premier run sans opérateur note, dans « ce que tu as lu » de son dépôt, chaque
fichier avec sa taille, la voie qui a donné le marqueur, et aucune ligne `LECTURE INCOMPLÈTE` ; s'il
en porte une, elle nomme les voies tentées. Il dit aussi, sous « Constaté ici » de la fiche, si une
sortie longue y est enregistrée dans un fichier (question L8 du guide).

### Ce que cette migration ne fait pas

Elle ne fait aucune rotation : elle les prépare. Elle ne change aucun contenu, hormis le retrait des
emojis, et ne déplace rien. Elle ne touche pas à `_archive/`, dont les pièces gardent leurs emojis.
Elle n'introduit aucun condensé de la mémoire : le fichier vivant, ramené sous son plafond, est la
seule lecture de run. Elle n'ouvre aucune capacité, et « Remplacement sans opérateur » ne change
pas. Le contrat de l'écran ne change pas (version 5) : `compagnon.html` reste celui de la 0.26.0,
lit les statuts sans emoji à l'identique, et ignore la section « Rotations ».

---

## 0.25.2 → 0.26.0

### Ce qui change

Le 06/10/2026, une tâche programmée dans le cloud a remplacé `report.md` d'une instance par le
connecteur Google Drive, dans l'ordre du §5quater. Le Drive en ligne était juste ; sur le poste, le
client de synchronisation a matérialisé le fichier sous `report (1).md`, sans aucun `report.md`
local. La session suivante l'a trouvé par son marqueur, comme prévu, puis l'a signalé, comme prévu
aussi : l'opérateur a dû renommer à la main. Ce n'était pas la première fois.

- **L'agent rend lui-même son vrai nom à un fichier qu'une synchronisation a renommé**, quand le cas
  est net, et seulement alors : huit conditions, vérifiées dans le même run, dont l'absence de toute
  autre écriture depuis 30 minutes (le fichier altéré compris) et, pour un dossier synchronisé, la
  contre-preuve dans le stockage partagé. Puis il vérifie, des deux côtés (NOYAU §5, nouveau « Un nom
  altéré »).
- **Ce qui n'est pas net reste signalé**, sans geste : vrai nom et variante coexistants (archivage du
  doublon identique proposé, conflit signalé s'ils diffèrent), plusieurs variantes, variante sans
  marqueur, fichier sans marqueur par nature.
- **Le geste relève du niveau 1**, « Mise à jour de la mémoire », avec ou sans opérateur. Ce n'est pas
  un remplacement : aucun contenu ne change, et il se défait par le geste inverse.
- **Rien ne se rétablit en silence** : ligne `RENOMMÉ` (ou `NOM ALTÉRÉ` quand il ne l'est pas) au bloc
  de fin de session, entrée dans « Détails » du journal, compte rendu du dépôt sans opérateur.
- **Un remplacement par le connecteur se vérifie aussi côté poste**, quand un poste est relié
  (§5quater, étape 6).
- **Une variante qui coexiste avec le vrai nom** fait replier un run sans opérateur, comme deux
  fichiers du même nom (§5quinquies, point 6).
- **Guides et fiche** : `hotes/google-drive.md` (cause constatée, étape 10 de la procédure de
  remplacement, nouvelle procédure « Rétablir un nom altéré »), `hotes/README.md` (formes connues par
  service), fiche `hotes/claude.md` (renommer sans copier ; une tâche dans le cloud ne voit pas les
  noms du poste).

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §0 point 1 (dernier paragraphe), §4bis point 9, §5 (deux lignes du bloc de
  fin de session, « Le marqueur dit aussi quel fichier c'est », le nouveau « Un nom altéré », la
  phrase « Une session sans cas… » du journal), §5quater (« Le remplacement », étape 6 ; « Laquelle,
  et quand », nouveau point), §5quinquies (point 6 de la prise en charge, tableau du repli).
- **`hotes/claude.md`** : remplacer la partie « Du gabarit » par celle de cette étiquette, sans
  toucher à « Constaté ici ». `hotes/codex.md` et `hotes/gemini.md` : rien. Une fiche qui ne dit pas
  comment renommer sans copier laisse la condition 8 du §5 non tenue : sous cet hôte, l'agent
  signale, il ne renomme pas.
- **`capabilities.md`** : zone manuelle. **Proposer** à l'opérateur le nouveau texte de la colonne
  « Ce que ça permet » de « Mise à jour de la mémoire », au niveau 1, tel qu'il est dans le gabarit
  de cette étiquette, et ne l'écrire que sur son accord. S'il refuse, proposer à la place, dans
  `noyau-local.md`, bloc du §5 : « Un nom altéré ne se rétablit jamais seul : je le signale et je
  propose le geste. » C'est un durcissement, permis. **Tant qu'il n'a pas tranché, tout nom altéré
  est signalé, sans geste.**
- **`procedures.md`**, si l'instance a recopié la procédure de remplacement du guide Google Drive :
  **proposer** d'y ajouter l'étape 10 et la ligne « Fragile » de cette étiquette, et d'ajouter la
  procédure « Rétablir un nom altéré par la synchronisation (côté poste) », identifiants de
  l'instance remplis, en gardant ses propres lignes « Fragile » et « Dernière exécution vérifiée ».
  Rien ne s'y écrit sans lui.
- **État des lieux, en lecture seule** : dans `ai-memory/` (sous-dossiers compris, `_archive/` exclu),
  `_a-integrer/` et `_ecran/`, chaque fichier dont le marqueur nomme un autre fichier que lui (hors
  provisoires `*.nouveau-*`), et chaque fichier dont le nom porte « (1) », « (2) » ou une mention de
  conflit. Pour chacun : son marqueur, l'existence ou non du vrai nom, les conditions du §5 qui
  tiennent et celles qui manquent. **Ne rien renommer pendant la migration** : la règle s'applique à
  partir de la session suivante, NOYAU recollé et ligne de `capabilities.md` tranchée.
- **`VERSION.md`** : passer la version courante à 0.26.0, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique. Si un écart déclaré portait sur des fichiers « (1) » renommés à la
  main, le marquer couvert par la 0.26.0.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
  `[fin de noyau-local.md]`. Tant qu'il n'est pas recollé, l'agent continue de signaler sans
  rétablir.
- **Trancher la ligne « Mise à jour de la mémoire »** de `capabilities.md` : accepter le nouveau
  texte, ou le refuser (l'agent pose alors le durcissement dans `noyau-local.md`, et il faut
  recoller une seconde fois).
- **Valider ou non** les ajouts proposés à `procedures.md`.
- **Pour les fichiers de l'état des lieux** : rien à faire à la main. La première session qui suit le
  recollage les rétablit si tout est net, et signale les autres, une ligne chacun.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « Un nom altéré » et « le fichier au nom altéré compris ».
`VERSION.md` porte 0.26.0. `capabilities.md` porte la nouvelle ligne, ou `noyau-local.md` le
durcissement.

**La suite** : au prochain fichier `<nom> (1).md` trouvé sur le poste, le bloc de fin de session porte
une ligne `RENOMMÉ`, avec « stockage partagé vérifié », et le journal de la session son entrée dans
« Détails » ; ou une ligne `NOM ALTÉRÉ` qui nomme la condition manquante. Le premier rétablissement
sur un dossier Google Drive dit si le Drive a gardé le même identifiant : c'est la question T21 du
guide, et la réponse remonte au dépôt (ligne `ÉCART`, ou « Constaté ici » de la fiche).

### Ce que cette migration ne fait pas

Elle ne renomme rien et ne recrée rien. Elle ne touche pas à `_archive/`, où rien ne se renomme
jamais, ni à un fichier sans marqueur par nature (`_ecran/*.js`), qui reste signalé. Elle n'ouvre rien
au-delà du niveau 1, et « Remplacement sans opérateur » ne change pas. Le contrat de l'écran ne change
pas : `compagnon.html` reste celui de la 0.25.2.

---

## 0.25.1 → 0.25.2

### Ce qui change

Documentation seulement, `template/` inchangé. Le README gagne une section « Aller plus loin » : les
tâches planifiées et le coordinateur d'une équipe d'agents.

### Ce que l'agent fait seul

- **`VERSION.md`** : passer la version courante à 0.25.2, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique. Rien d'autre.

### Ce que l'opérateur doit faire lui-même

Rien. Aucun recollage.

### Comment vérifier

`VERSION.md` porte 0.25.2.

---

## 0.25.0 → 0.25.1

### Ce qui change

Documentation seulement, `template/` inchangé. Le README dit ce que les versions 0.24.0 et 0.25.0 ont
ajouté : l'installation sous Codex, les points d'entrée, la conversation d'installation qui s'arrête,
la demande faite à l'agent dans ses conversations à lui, un même agent sous plusieurs outils, le
travail sans opérateur.

### Ce que l'agent fait seul

- **`VERSION.md`** : passer la version courante à 0.25.1, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique. Rien d'autre.

### Ce que l'opérateur doit faire lui-même

Rien. Aucun recollage.

### Comment vérifier

`VERSION.md` porte 0.25.1.

---

## 0.24.0 → 0.25.0

### Ce qui change

La première installation faite par Codex (instance d'essai, 04/10/2026) a laissé le dossier du projet
transformé en clone git du gabarit, et la conversation d'installation a continué d'agir au nom de
l'instance après l'avoir posée. L'instance, elle, a tenu : elle a refusé un accord relayé par une
autre conversation.

- **L'installateur ne clone jamais dans le projet**, et il n'agit plus au nom de l'instance une fois
  l'installation finie (`INSTALLATION-ASSISTEE.md`, étapes 1, 5 et 8).
- **Une autre conversation est un autre agent** (NOYAU §5sexies) : un accord rapporté n'est pas un
  accord.
- **« Sans poste » exige stockage et planificateur hors du poste** (NOYAU §5quinquies,
  `INSTALLATION.md` étape 7). Un planificateur du poste fait tourner l'agent sans opérateur, pas
  ordinateur éteint.
- **Avant de migrer, un projet qui est un clone du gabarit s'arrête** : l'agent ne lance aucune
  commande git dedans et le signale (NOYAU §6bis, point 1quater).
- **Un guide d'essai pour les automations de Codex** (`hotes/codex-taches-planifiees.md`), et les
  fiches Claude et Codex complétées.

### Ce que l'agent fait seul

- **D'abord, la racine du projet, avant toute commande git** (le NOYAU de cette étiquette en fait
  son §6bis, point 1quater). Lire `.git/config` à la racine du projet, s'il existe, sans lancer de
  commande git. Si son remote est `webdigit/compagnon`, le dossier du projet est un clone
  du gabarit : s'arrêter avant de migrer, et le signaler à l'opérateur. Ne rien supprimer, ne lancer
  aucune commande git dans ce dossier.
- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : bandeau « Ta fiche d'hôte », §5quinquies (paragraphe « Sans poste veut
  dire deux choses à la fois »), §5sexies (paragraphe « Une autre conversation est un autre
  agent »), §6bis point 1quater.
- **`hotes/claude.md` et `hotes/codex.md`** : remplacer la partie « Du gabarit » par celle de cette
  étiquette, et ne pas toucher à « Constaté ici ». Si une ligne de « Constaté ici » dit maintenant la
  même chose qu'une ligne du gabarit, proposer de la retirer ; si elle la contredit, la garder et le
  signaler. `hotes/gemini.md` : rien.
- **`procedures.md`** : une procédure qui décrit un run lancé par un planificateur du poste comme un
  run « sans poste » se signale, avec la correction proposée (« sur le poste »).
- **`VERSION.md`** : passer la version courante à 0.25.0, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique.

### Ce que l'opérateur doit faire lui-même

**Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
`[fin de noyau-local.md]`.

**Si l'agent a signalé un clone du gabarit à la racine** : retirer à la main, à la racine du projet,
le dossier `.git` et tout ce qui vient du gabarit (`.gitignore`, `template/`, `entrees/`, `hotes/`,
`ecran/`, et les fichiers du dépôt à la racine : `README.md`, `CHANGELOG.md`, `DOCTRINE.md`,
`FORMAT.md`, `INSTALLATION.md`, `INSTALLATION-ASSISTEE.md`, `MIGRATIONS.md`, `PUBLICATION.md`,
`LICENSE`) : l'agent en donne la liste, en ne retenant que ceux qui sont bien ceux du dépôt. Ne restent que `ai-memory/`, les trois
points d'entrée et `compagnon.html`. Le `template/NOYAU-instructions-projet.md` qui traînerait est
exactement le fichier qu'on colle par erreur. Puis relancer « mets-toi à jour ».

**Si une tâche ou une automation de l'instance a été créée depuis une autre conversation** que la
sienne (celle d'installation, par exemple) : la supprimer, et la recréer depuis une conversation de
l'instance si elle sert encore.

### Comment vérifier

**Le texte** : le NOYAU recollé contient « Une autre conversation est un autre agent » et « Sans
poste veut dire deux choses à la fois ». `VERSION.md` porte 0.25.0. Aucun `.git` du gabarit à la
racine du projet.

**La suite** : la prochaine consigne relayée par une autre conversation est préparée et proposée,
jamais exécutée ; un run lancé par un planificateur du poste ne se dit jamais « sans poste ».

---

## 0.23.0 → 0.24.0

### Ce qui change

Le premier essai d'une instance sous un autre hôte que Claude (Codex, instance Vincent, 04/10/2026)
a montré que la méthode passe d'un outil à l'autre, mais pas ce qui l'allume ni ce qui dépend de
l'outil : le point d'entrée de Codex datait d'un mois et ne nommait pas `noyau-local.md`, et une
procédure écrite pour un hôte en aurait égaré un autre.

- **Un point d'entrée par hôte, les trois identiques** : `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, à la
  racine, depuis le nouveau dossier `entrees/` du dépôt. Ils ne portent rien de propre à l'instance.
- **Une fiche par hôte**, `ai-memory/hotes/claude.md`, `codex.md`, `gemini.md` : ce que l'outil sait
  faire et ne sait pas faire. Chaque hôte ne lit que la sienne, d'office.
- **Trois consignes rappelées au moment où elles servent** : le périmètre du marqueur (§0 point 1),
  le contrat de `report.md` (§0 point 7, §5bis point 10), la ligne du repère des cas (§5).
- **Le journal porte l'hôte** de la session, pour comparer.

### Ce que l'agent fait seul

- **D'abord, avant de remplacer quoi que ce soit : les points d'entrée.** C'est un préalable, comme
  l'extraction du NOYAU (§6bis, point 1bis), et pour la même raison : une migration ne s'applique pas
  sur un fichier qui porte du propre. Le NOYAU que tu suis en migrant est encore celui de 0.23.0,
  qui ne connaît pas ce contrôle : tu le fais d'après le point 1ter du NOYAU de **cette** étiquette.
  Pour chacun des trois, à la racine du projet, comparé au modèle d'`entrees/` à cette étiquette,
  lignes `@`, ligne `Hôte` et fiche nommée retirées :
  - **absent** : le poser depuis `entrees/`, nom de l'agent rempli ;
  - **conforme** : n'y rien changer ;
  - **divergent sans rien de propre**, c'est-à-dire l'ancien `CLAUDE.md` du gabarit (« Lis
    `AGENTS.md` en premier », `@AGENTS.md`) : l'archiver, puis poser le modèle. Le nouveau
    n'importe plus `AGENTS.md`, devenu le point d'entrée de Codex : l'importer ferait lire à Claude
    le nom de la fiche de Codex ;
  - **porteur de propre** (mission, règle d'isolation, interdits, liste de documents, façon de
    travailler) : lister ce propre, **proposer** de le ranger dans `noyau-local.md`, dans le bloc de
    la section du NOYAU qu'il complète, et attendre l'accord. Avec l'extraction du NOYAU
    (§6bis, point 1bis), ce sont les deux seules écritures dans `noyau-local.md` de cette migration,
    faites avant elle. Puis
    archiver l'ancien fichier et poser le modèle.

  L'archive va dans `_archive/racine/<AAAA-MM>/<nom>-avant-<AAAA-MM-JJ-HHMM>.md`. Un point d'entrée
  n'a pas de marqueur : la copie se vérifie par son empreinte, identique à l'original, **avant** de
  le remplacer.
- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : bandeau d'en-tête, liste du cerveau, « Ta fiche d'hôte » (nouveau), §0
  points 1 et 7, §5 (ligne `Hôte` du journal, repère des cas), §5bis point 10, §5septies point 2,
  §6bis points 1ter et 3, §7bis.
- **`hotes/`** : créer le dossier dans `ai-memory/` et y copier les trois fiches de
  `template/hotes/`, telles quelles. Puis relire `procedures.md` et la section « Écarts assumés » de
  `VERSION.md` : ce qui touche **toute** session sur un hôte (l'outil qui lit en entier, un chemin de
  montage, l'outil qui écrit, un outil absent) appartient à la fiche de cet hôte, sous son titre
  « Constaté ici ». **Proposer** la liste des déplacements, avec le statut de chaque ligne, et ne
  déplacer qu'après accord. Une procédure qui fige un nom de montage ou de dossier se signale : elle
  doit dire comment le retrouver.
- **`operational-state.md`** : si le dernier numéro de cas est noté ailleurs que sur la ligne
  `Dernier cas inscrit` de « Cas traités », l'y ramener, l'ancien en « Précédent », et retirer la
  section qui le portait. Reprendre depuis le gabarit le bandeau de « Cas traités ».
- **`procedures.md`** : reprendre depuis le gabarit le paragraphe « Ce qui touche toute session sur
  un hôte ne va pas ici ».
- **`README.md`** de l'instance : reprendre depuis le gabarit l'encadré « Commence ici » et les
  couches HÔTE et ENTRÉE.
- **`report.md`**, s'il existe : rien maintenant. Le prochain rapport suit le §5bis point 10 : si
  l'actuel porte une clé ou un titre hors gabarit, le signaler en une ligne.
- **`_ecran/etat.js`**, s'il existe : `hotes/*.md` s'ajoute à `non_transportes`.
- **`VERSION.md`** : passer la version courante à 0.24.0, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique. Un écart déclaré qui n'était qu'un constat d'hôte et qui est parti
  dans une fiche se marque résolu, avec le renvoi.

**Aux migrations suivantes**, une fiche d'hôte ne se remplace jamais en entier : seule sa partie
« Du gabarit » suit l'étiquette, « Constaté ici » appartient à l'instance et n'est pas touchée.

### Ce que l'opérateur doit faire lui-même

**Recoller, NOYAU puis spécificités**, dans les Instructions de chaque projet claude.ai, et vérifier
que le texte collé finit par `[fin de noyau-local.md]`. Les points d'entrée de la racine, eux, se
lisent depuis le disque : rien à coller.

**Valider ou non** chaque ligne proposée pour `noyau-local.md` (le propre d'un ancien point d'entrée)
et pour les fiches d'hôte (ce qui sort de `procedures.md` ou de `VERSION.md`).

### Comment vérifier

**Le texte** : le NOYAU recollé contient « Ta fiche d'hôte ». `VERSION.md` porte 0.24.0.
`ai-memory/hotes/claude.md`, `codex.md` et `gemini.md` finissent par leur marqueur. À la racine,
`CLAUDE.md`, `AGENTS.md` et `GEMINI.md`, lignes `@`, ligne `Hôte` et fiche nommée retirées, sont
identiques.

**La suite** : à la session suivante, l'agent nomme sa fiche d'hôte en ouverture, et le journal porte
la ligne `Hôte`. Sous un autre hôte que Claude, il nomme la fiche de cet hôte, et ce que le NOYAU
demande et que cet hôte ne permet pas apparaît comme non fait, avec la raison, jamais comme fait.

---

## 0.22.1 → 0.23.0

### Ce qui change

La première relance autonome d'une équipe compagnon (04/10/2026) a montré que la règle ne suffisait
pas : le texte de la tâche du coordinateur l'interdisait, et un membre replié passait pour absent.

- **Un repli se dit.** Un membre replié remplace quand même son `report.md`, `statut: repli`. La
  fenêtre d'écrivain concurrent vaut 30 minutes, et `report.md` n'en fait pas partie.
- **Un agent ne modifie jamais ses propres consignes** (NOYAU §6). Le texte d'une tâche plus
  restrictif que `capabilities.md` l'emporte, d'où un texte de tâche coordinateur qui délègue au
  registre.
- **Le coordinateur peut gagner d'autres actions sur la tâche d'un membre** (test, suspension,
  texte), capacité par capacité, membre par membre (§5septies, point 8).

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §5bis point 6, §5quinquies point 6 et « Le repli », §5sexies point 4,
  §5septies (interdits, points 2, 5, 7 et 8), §6.
- **`noyau-local.md`** : si une spécificité fixe une fenêtre d'écrivain concurrent plus courte que
  30 minutes, elle n'a plus d'effet. Proposer à l'opérateur de la retirer ou de l'allonger.
- **`report.md`**, s'il existe : rien. `repli` servira au premier run replié.
- **`capabilities.md`** : son bandeau « Grades par compétence » gagne un paragraphe sur l'ouverture
  hors grade. Zone manuelle : proposer à l'opérateur de le reprendre, tel quel, depuis le gabarit.
- **Si l'instance a un `equipe.md`** (coordinateur) : proposer à l'opérateur, sans rien écrire
  dans `capabilities.md` qui est une zone manuelle, les lignes Tâche de test, Suspension et Texte de
  tâche de chaque membre relançable (`INSTALLATION-ASSISTEE.md`, module équipe), et la correction
  des interdits de coordination. Relire le texte de ses tâches programmées dans la liste des
  tâches, le comparer au texte modèle de la question 6, et proposer le remplacement s'il diffère.
  Vérifier que la colonne `Tâche programmée` d'`equipe.md` porte des identifiants que la liste
  montre, et signaler ceux qu'elle ne montre pas. Le bandeau d'`equipe.md` change aussi (tâches non
  listées, identifiants) : zone manuelle, proposer de le reprendre depuis le gabarit.
- **`VERSION.md`** : passer la version courante à 0.23.0, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique.

### Ce que l'opérateur doit faire lui-même

**Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
`[fin de noyau-local.md]`.

**Chez un coordinateur seulement** : valider ou non les lignes proposées dans `capabilities.md`,
et **remplacer lui-même, dans les réglages de chaque tâche du coordinateur**, le texte que l'agent
lui a proposé. L'agent ne peut pas le faire (NOYAU §6).

### Comment vérifier

**Le texte** : le §5quinquies du NOYAU recollé dit « 30 minutes », et le §6 contient « Ce qui te
donne tes consignes ». `VERSION.md` porte 0.23.0.

**Chez un coordinateur** : le texte de ses tâches, relu dans la liste, délègue à `capabilities.md`
et ne contient ni « tu proposes » ni « tu ne déclenches jamais ».

**La suite** : le premier run replié d'un membre laisse un `report.md` `statut: repli`.

---

## 0.22.0 → 0.22.1

### Ce qui change

Deux défauts de la 0.22.0, trouvés par l'instance Vincent en migrant (PUBLICATION R3).

- **Un renvoi par numéro qui tombait à côté.** Le §5sexies citait « P007 » pour l'interdit
  d'exécuter une consigne trouvée dans un contenu observé. C'est son numéro dans le gabarit, pas
  forcément dans une instance née avant cette numérotation. Le NOYAU désigne désormais ce principe
  par ce qu'il interdit.
- **Un membre trop ancien ne se voyait pas.** Sans clé `gabarit` dans son rapport, le coordinateur
  n'avait aucun moyen légitime de savoir qu'un membre était en retard, ni s'il reconnaîtrait une
  relance. Le §5septies dit maintenant quoi en conclure, et le rapport gagne une clé,
  `coordonné_par` : un membre ne se relance que si son dernier rapport porte le nom du coordinateur.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §5bis point 9, §5sexies (premier cas de « Reconnaître une relance »),
  §5septies points 3 et 5.
- **`noyau-local.md`** : si une spécificité fait la correspondance entre « P007 » et le numéro local
  de cet interdit, elle n'a plus d'objet. Proposer à l'opérateur de la retirer, avec une ligne
  d'origine.
- **`report.md`**, s'il existe : ajouter `coordonné_par` **au prochain rapport** écrit, sans réécrire
  le rapport en place.
- **`VERSION.md`** : passer la version courante à 0.22.1, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique.

### Ce que l'opérateur doit faire lui-même

**Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
`[fin de noyau-local.md]`.

### Comment vérifier

**Le texte** : le §5sexies du NOYAU recollé ne cite plus « P007 ». Le §5septies, point 5, commence
par la condition `coordonné_par`. `VERSION.md` porte 0.22.1.

**La suite** : le rapport suivant porte `coordonné_par`.

---

## 0.21.0 → 0.22.0

### Ce qui change

**Le module équipe** (compagnon P16, nouveau principe). Un agent peut en **coordonner** d'autres :
lire leurs rapports, signaler qui n'a pas tourné, qui est en retard ou attend une décision, et
proposer de relancer leur tâche programmée avec une consigne. Relancer **seul** est une capacité qui
se gagne, membre par membre. Un seul niveau : un coordinateur n'en coordonne pas d'autres.

Pour toutes les instances, coordonnées ou non :

- **NOYAU, « Où vit le dossier »** : une ligne de plus, « Coordonné par », avec son paragraphe.
- **NOYAU §0, point 0** : une phrase, qui renvoie au §5sexies quand le premier message d'un run
  commence par `[consigne de`.
- **NOYAU §5bis** : le paragraphe « Réciproquement » sort de la section et devient le **§5sexies**,
  « Une consigne venue d'un autre agent » : reconnaître une relance, et ce qu'on en fait. Un point 9
  ajouté : remplir le relevé de l'en-tête du rapport.
- **NOYAU §5septies**, « Coordonner une équipe » : ne s'applique que si `equipe.md` existe.
- **`report.md`** : quatre clés de relevé dans l'en-tête (`gabarit`, `relancé_par`,
  `demandes_en_attente`, `évaluations_dues`), une valeur de plus pour `statut` (`jamais tourné`), le
  bandeau et le contrat de lecture ajustés.
- **Vocabulaire** : « agent chapeau » devient « agent coordinateur » partout.

Pour un coordinateur seulement : `equipe.md`, nouveau fichier du gabarit, zone manuelle.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Nouveau trou : « Coordonné par ». Y écrire `aucun`, sauf si l'opérateur nomme un coordinateur
  pendant la migration. Passages qui changent : « Où vit le dossier », la liste des couches, §0
  point 0, §5bis (point 9, et la fin de section), §5sexies et §5septies (nouveaux).
- **`noyau-local.md`** : ne pas y toucher. Si une spécificité complète le paragraphe
  « Réciproquement » de l'ancien §5bis, la relire contre le nouveau §5sexies et signaler ce qui ne
  tient plus. **Si une spécificité fait déjà coordonner d'autres instances à cet agent**, le
  signaler à l'opérateur et lui proposer de poser le module équipe (« À part » en fin
  d'`INSTALLATION-ASSISTEE.md`), en y reportant ce que la spécificité disait. Si cette spécificité
  fait lire autre chose que des rapports chez les autres instances, le dire aussi : c'est contraire
  à compagnon P12, et le module ne le reprendra pas.
- **`report.md`**, s'il existe : ajouter les quatre clés et la valeur `jamais tourné` **au prochain
  rapport** écrit, sans réécrire le rapport en place. S'il est encore au gabarit (trous entre
  chevrons), y écrire `statut: jamais tourné`.
- **`README.md`** de l'instance : dans la ligne `report.md` de la carte des fichiers, remplacer
  « agent chapeau » par « agent coordinateur », et ajouter le bloc « Couche COORDINATION » de cette
  étiquette après la couche INTERFACE.
- **`equipe.md`** : ne pas le poser. Il ne se pose que par la procédure du module équipe.
- **`VERSION.md`** : passer la version courante à 0.22.0, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique.

### Ce que l'opérateur doit faire lui-même

**Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
`[fin de noyau-local.md]`.

**Décider s'il veut un coordinateur**, et lequel. Rien n'est à faire s'il n'en veut pas. S'il en
veut un : poser le module chez lui (« À part : poser le module équipe »), puis coller chez chaque
membre le texte que l'agent lui aura préparé, et recoller chez chacun.

### Comment vérifier

**Le texte** : le NOYAU recollé porte la ligne « Coordonné par » dans « Où vit le dossier », et les
sections §5sexies et §5septies. `VERSION.md` porte 0.22.0.

**La suite** : le rapport suivant porte `gabarit` et `relancé_par`. Chez un coordinateur,
`equipe.md` existe, chaque membre y a sa ligne, et la spécificité locale reprise est retirée de
`noyau-local.md` avec une ligne d'origine.

### Ce que cette migration ne fait pas

Elle ne pose aucun coordinateur d'office, et n'ouvre aucune relance. **Tant que les essais TR1 et
TR7 de `hotes/claude-taches-programmees.md` ne sont pas passés, un coordinateur propose ses
relances : il ne les fait pas, même si la capacité était ouverte.**

---

## 0.20.1 → 0.21.0

### Ce qui change

**Des valeurs, facultatives** (compagnon P15, nouveau principe). `principles.md` gagne une section
« Valeurs », entre « Comment l'opérateur travaille » et « Échelle d'autonomie » : deux ou trois
valeurs au plus, classées, chacune avec ce qu'elle veut dire pour l'opérateur et au moins une
situation concrète de son métier. Le NOYAU porte la consigne là où l'agent produit (§0, point 5, un
paragraphe ajouté) : quand rien ne tranche, pencher du côté des valeurs, dans leur ordre, et dire
quand une valeur a fait pencher. Le §4bis, point 2, traite la règle qui contredit une valeur.
`INSTALLATION-ASSISTEE.md` pose la question à l'installation, avec mise en situation.

Sans valeur déclarée, rien ne change dans le comportement de l'agent.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §0 point 5 (un paragraphe ajouté), §4bis point 2 (deux phrases ajoutées).
- **`principles.md`** : c'est une zone manuelle, mais l'ajout d'une section vide est de la
  structure. Y insérer la section « Valeurs » de cette étiquette, **encadré et ligne « Aucune valeur
  déclarée » compris**, entre « Comment l'opérateur travaille » et « Échelle d'autonomie », sans
  toucher à une seule autre ligne. Si l'instance n'a pas ces deux sections, l'insérer juste avant la
  ligne de pied de page, et le signaler.
- **`noyau-local.md`** : ne pas y toucher. Si une spécificité dit déjà comment arbitrer, ou porte
  quelque chose qui ressemble à une valeur (« toujours privilégier la relation client »), la
  signaler à l'opérateur : c'est peut-être une valeur qui s'ignore, et il décide où elle vit.
- **`VERSION.md`** : passer la version courante à 0.21.0, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique.

### Ce que l'opérateur doit faire lui-même

**Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
`[fin de noyau-local.md]`.

**Décider s'il veut des valeurs.** L'agent le lui propose en une ligne à la fin de la migration,
sans insister : « aucune » est une réponse complète. S'il en veut, l'agent mène l'entretien de
l'étape 3, question 6, d'`INSTALLATION-ASSISTEE.md` (une valeur à la fois, mise en situation sur
une compétence active, hiérarchie donnée puis éprouvée sur une situation de conflit), propose le texte, et l'écrit dans
`principles.md` sous sa dictée, une fois le texte validé.

### Comment vérifier

**Le texte** : le NOYAU recollé porte au §0, point 5, le paragraphe qui commence par « Quand rien ne
tranche entre deux façons de faire ». `principles.md` porte la section « Valeurs », et rien d'autre
n'y a bougé. `VERSION.md` porte 0.21.0.

**La suite**, si des valeurs ont été déclarées : la première fois qu'une valeur fait pencher un
travail, l'agent l'écrit en une ligne (« V1 a tranché : … »).

---

## 0.20.0 → 0.20.1

### Ce qui change

Rien dans `template/`. Le `README.md` du dépôt gagne une section « Bien s'en servir ».

### Ce que l'agent fait seul

- **`VERSION.md`** : passer la version courante à 0.20.1, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique (« documentation du dépôt seulement, rien à migrer »).
- Rien d'autre.

### Ce que l'opérateur doit faire lui-même

Rien. Le NOYAU n'a pas changé : pas de recollage.

### Comment vérifier

`VERSION.md` porte 0.20.1 et son étiquette ; aucun autre fichier de `ai-memory/` n'a été modifié.

---

## 0.19.2 → 0.20.0

### Ce qui change

**Une certitude se gagne contre sa contre-preuve** (compagnon P14, nouveau principe). Le NOYAU porte
la consigne là où l'agent affirme : §0, point 5, un paragraphe ajouté. Avant d'affirmer une chose
comme certaine, l'agent cherche ce qui la contredirait, par un autre chemin que sa première
recherche ; sans contre-preuve cherchée, il écrit ce qu'il a constaté et par quelle recherche, pas la
conclusion. Le §5bis, point 2, y renvoie pour la vérification d'une ligne « Fait ».

Aucun fichier nouveau, aucune section retirée. Les autres fichiers de `ai-memory/` ne changent pas.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §0 point 5 (un paragraphe ajouté), §5bis point 2 (une phrase ajoutée).
- **`noyau-local.md`** : ne pas y toucher. Si une spécificité traite déjà de la vérification avant
  d'affirmer (une règle maison sur les recherches dans une boîte mail, par exemple), la relire contre
  le nouveau texte et la signaler à l'opérateur si elle fait doublon. Une spécificité qui **durcit**
  (exiger deux contre-recherches, ou une source précise) reste valable et l'emporte : le local peut
  durcir, jamais desserrer.
- **`learned-rules.md`** : ne rien réécrire. Si une règle de l'instance dit déjà la même chose pour
  un domaine, la signaler à l'opérateur : elle reste, et elle peut désormais citer compagnon P14 dans
  son origine à la prochaine écriture qui la touche.
- **`VERSION.md`** : passer la version courante à 0.20.0, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique.

### Ce que l'opérateur doit faire lui-même

**Recoller, NOYAU puis spécificités**, et vérifier que le texte collé finit par
`[fin de noyau-local.md]`. Tant que ce n'est pas fait, les sessions n'ont pas la consigne sous les
yeux au moment d'affirmer.

### Comment vérifier

**Le texte** : le NOYAU recollé porte au §0, point 5, le paragraphe qui commence par « Avant
d'affirmer quoi que ce soit comme certain », et au §5bis, point 2, la phrase « Vérifier, c'est
chercher l'échec ». `VERSION.md` porte 0.20.0.

**La suite** : la prochaine fois que l'agent conclut qu'une chose n'existe pas, ou qu'une action a
réussi, il dit quelle contre-recherche il a faite ; ou, s'il n'en a pas fait, il écrit « rien trouvé
avec <telle recherche> » au lieu de « n'existe pas ».

---

## 0.19.1 → 0.19.2

### Ce qui change

Rien dans `template/`. Le `README.md` du dépôt précise où lancer l'installation assistée.

### Ce que l'agent fait seul

- **`VERSION.md`** : passer la version courante à 0.19.2, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique (« documentation du dépôt seulement, rien à migrer »).
- Rien d'autre.

### Ce que l'opérateur doit faire lui-même

Rien. Le NOYAU n'a pas changé : pas de recollage.

### Comment vérifier

`VERSION.md` porte 0.19.2 et son étiquette ; aucun autre fichier de `ai-memory/` n'a été modifié.

---

## 0.19.0 → 0.19.1

### Ce qui change

Rien dans `template/`. La version ajoute une procédure d'installation assistée, à la racine du dépôt
(`INSTALLATION-ASSISTEE.md`), et réorganise le `README.md` du dépôt. Ces fichiers servent à poser une
instance neuve ; une instance en service ne les lit pas.

### Ce que l'agent fait seul

- **`VERSION.md`** : passer la version courante à 0.19.1, mettre à jour la ligne **Alignée sur**, et
  ajouter la ligne d'historique (« documentation du dépôt seulement, rien à migrer »).
- Rien d'autre. Ni le NOYAU, ni `noyau-local.md`, ni aucun autre fichier de l'instance.

### Ce que l'opérateur doit faire lui-même

Rien. Le NOYAU n'a pas changé : pas de recollage.

### Comment vérifier

`VERSION.md` porte 0.19.1 et son étiquette ; aucun autre fichier de `ai-memory/` n'a été modifié.

---

## 0.18.0 → 0.19.0

### Ce qui change

**Une évaluation qui ne peut rien changer ne mobilise plus l'opérateur.** Jusqu'ici, toute
évaluation due produisait le même dossier et la même séance, y compris quand le compte montrait
d'avance qu'aucune montée, aucune rétrogradation et aucune fermeture n'étaient possibles. Le NOYAU
définit désormais l'évaluation **sans issue** (§6ter, point 1bis), sur quatre conditions qui se
comptent, et ce qu'elle devient (point 1ter) : une ligne de constat, une cellule `sans issue :
<critère bloquant>` au registre, un compte refait en silence à chaque session, et le passage à
`en attente` le jour où il change. `Depuis le` ne bouge pas. Le rituel (§0, point 3) applique ce
test avant de signaler, et la passe de contrôle (§4bis, point 5) vérifie qu'aucune ligne sans issue
ne dort.

**Les échéances de volume par défaut sont relevées** : stagiaire, junior et medior couvrent
désormais l'écart de cas jusqu'au grade suivant. La grille gagne une consigne de calibrage sur le
volume réel.

**L'écran** passe au contrat 5 : une évaluation `sans issue` s'affiche en veille, hors de la file
« Évaluations dues ».

Aucun fichier nouveau, aucune section retirée.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §0 point 3 (le test avant de signaler), §4bis point 5, §5 (ligne
  `ÉVALUATION DUE` du bloc de fin de session), §6ter points 1bis et 1ter (nouveaux), 2, 3 et 7.
- **`noyau-local.md`** : ne pas y toucher. Si une spécificité complète le §0 point 3 ou le §6ter,
  la relire contre le nouveau texte et la signaler à l'opérateur si elle n'a plus de sens. Un
  complément qui **durcit** l'évaluation (par exemple, un dossier complet exigé même sans issue)
  reste valable et l'emporte : le local peut durcir, jamais desserrer.
- **`capabilities.md`**, structure seulement : reporter le paragraphe « Une évaluation qui ne peut
  rien changer » dans le bandeau des grades, le paragraphe « Une évaluation sans issue s'inscrit
  aussi » dans le bandeau du registre, et la ligne de pied qui passe de trois à quatre exceptions.
  **Ne pas toucher aux valeurs de la grille**, ni aux lignes du registre existantes.
- **La grille, proposée et non écrite.** C'est une zone manuelle. Comparer la colonne « Évaluation
  suivante » de l'instance à celle de cette étiquette, et montrer à l'opérateur, grade par grade :
  sa valeur, celle du gabarit, et le volume réel de la compétence (cas au journal par semaine). Si
  l'instance a déjà ajusté ses valeurs, les siennes restent : on les montre, on ne propose rien de
  plus que la comparaison. La consigne de calibrage entre dans le texte au-dessus du tableau, elle,
  puisque c'est de la structure.
- **Les évaluations en attente**, au registre. Pour chaque ligne `Évaluation · … en attente`, faire
  le test du §6ter point 1bis. Une évaluation qui s'avère sans issue est **montrée à l'opérateur**
  avec son critère bloquant ; sur son accord, sa cellule passe à `sans issue : <critère>`. Sans son
  accord, elle reste `en attente`. Aucune ligne ne change de statut en silence.
- **Si l'instance a un écran** : remplacer `compagnon.html` par celui de cette étiquette, et mettre
  la ligne `Écran` de `VERSION.md` à jour. `etat.js` ne change pas de forme.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier le marqueur `[fin de noyau-local.md]`. Tant
  que ce n'est pas fait, les sessions continuent de préparer un dossier pour chaque évaluation due.
- **Trancher la grille** : garder ses échéances ou reprendre celles du gabarit, grade par grade.
- **Valider** le passage à `sans issue` des évaluations déjà en attente, ligne par ligne.

### Comment vérifier

**Le texte** : le NOYAU recollé porte les points 1bis et 1ter au §6ter ; `capabilities.md` porte
les deux paragraphes et le pied à quatre exceptions ; la grille porte les valeurs que l'opérateur a
choisies, et pas d'autres.

**La suite** : à la prochaine évaluation due dont le compte bloque la montée, sur une compétence
stagiaire sans capacité au-dessus du niveau 1, l'agent dit une ligne au lieu de préparer un dossier,
et le registre porte `sans issue : <critère>`. À la session suivante, il n'en reparle pas. Le jour
où le critère est rempli, la ligne passe `en attente` et le dossier est préparé. Une récidive sur
une compétence junior ou au-delà produit toujours un dossier.

**L'écran**, s'il est posé : la ligne sans issue apparaît en veille sous « Évaluations dues », et
n'est comptée ni dans la file ni comme non inscrite.

---

## 0.17.0 → 0.18.0

### Ce qui change

**Le récit va au journal, l'état garde une ligne.** Le fichier de journal d'une session (0.17.0)
gagne trois sections : « Décisions de l'opérateur », « Clos » et « Détails ». Un point chaud tranché
sort de l'état tout de suite. Les observations reçoivent une section à elles dans
`operational-state.md`, une ligne chacune. Le registre de `capabilities.md` ne garde que la décision
et un renvoi, et les conditions restent au catalogue.

Aucun fichier nouveau dans le gabarit, aucune section retirée. L'écran garde le contrat 4, mais
il est corrigé : depuis la 0.17.0, il ne comptait pas les cas des fichiers de `journal/`.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §3 (ligne **O**), §5 (bloc de fin de session, format du fichier de
  journal, « Le récit va ici, l'état garde une ligne », session sans cas), §6ter point 4.
- **`operational-state.md`** : reporter les bandeaux de cette étiquette (en-tête, « Points chauds »)
  et ajouter la section « Observations » avant « Motifs ouverts ». Structure seulement.
- **`capabilities.md`** : reporter le paragraphe « Une ligne dit qui a décidé quoi » dans le
  bandeau du registre. Structure seulement.
- **`README.md`** : reporter les deux lignes du tableau des fichiers (`operational-state.md`,
  `journal/`).
- **Si l'instance a un écran** : remplacer `compagnon.html` par celui de cette étiquette, et mettre
  la ligne `Écran` de `VERSION.md` à jour. `etat.js` ne change pas de forme.

### Le rangement : l'agent propose, l'opérateur valide

C'est la seule partie de cette migration qui déplace du contenu. Elle ne se fait ni par script ni
sans accord (compagnon P11), et **rien ne se reformule sans que le texte d'origine soit conservé
intact** au journal.

1. **Lire en entier**, marqueur compris, par la voie brute : `operational-state.md` et
   `capabilities.md`.
2. **Préparer le fichier de journal de la session de migration** (format du NOYAU §5), sans le
   créer encore :
   - dans « Clos », chaque point chaud déjà tranché (barré, « fait », « clos », « à retirer »),
     **texte d'origine complet** ;
   - dans « Décisions de l'opérateur », pour chaque ligne du registre dont une cellule dépasse une
     phrase, **la ligne d'origine complète**, sous un numéro D ;
   - dans « Détails », pour chaque observation qui dépasse une ligne, **son texte d'origine
     complet**, sous son identifiant.
3. **Préparer les nouvelles versions** : l'état sans les points clos, avec ses observations sur
   une ligne chacune (renvoi vers « Détails ») dans la section « Observations » ; le registre avec
   des lignes courtes qui renvoient à leur D. Une condition qui n'était écrite qu'au registre monte
   dans la colonne `Condition` de sa capacité, au catalogue.
4. **Montrer à l'opérateur**, avant toute écriture : chaque ligne du registre, avant et après, **une
   par une**, puisque c'est une zone manuelle ; puis la liste des points clos et des observations
   raccourcies. Il valide, corrige ou refuse ligne par ligne. Une ligne refusée reste telle quelle.
5. Sur son accord : **créer** le fichier de journal, le **relire** par la voie brute et vérifier que
   chaque texte retiré s'y retrouve à l'identique, et que son marqueur est la dernière ligne.
6. **Seulement alors**, remplacer `operational-state.md` et `capabilities.md` (§5quater, nom
   provisoire sur un hôte en création seule), en un lot. Les anciennes versions partent dans
   l'archive.
7. Le bloc de fin de session dit combien de points sont sortis, combien de lignes du registre ont
   été raccourcies, combien d'observations, et le nom du fichier de journal.

Si un texte retiré ne se retrouve pas à l'étape 5, on s'arrête : rien n'est remplacé, le fichier de
journal reste pour comparaison, et l'opérateur tranche.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier le marqueur `[fin de noyau-local.md]`.
- **Valider le rangement**, ligne par ligne pour le registre (étape 4 ci-dessus).

### Comment vérifier

**Le rangement** : « Points chauds » ne porte plus aucune ligne barrée ni close ; chaque ligne du
registre tient en une phrase par cellule, et son renvoi D se retrouve dans le fichier de journal ;
chaque observation tient sur une ligne. `operational-state.md` et `capabilities.md` sont plus courts
qu'avant, et rien de ce qui en est sorti n'a disparu : tout est au journal ou dans l'archive.

**L'écran**, s'il est posé : le nombre de cas qu'il affiche pour une compétence est celui du
journal.

**La suite** : à la prochaine décision de l'opérateur, ses mots entrent au journal de la session et
la ligne du registre y renvoie. Au prochain point chaud tranché, il sort de l'état dans la même
écriture.

---

## 0.16.1 → 0.17.0

### Ce qui change

**Le journal des cas sort d'`operational-state.md`.** Il vit désormais dans `ai-memory/journal/`,
un fichier par session, créé une fois et jamais réécrit. `operational-state.md` redevient un état
court, et son remplacement ne recopie plus tout l'historique dans l'archive. L'évaluation compte
les cas dans `journal/`.

**L'archive se range par mois**, pour ce qui y entre désormais.

**L'écran passe au contrat 4** : il lit les cas dans `journal/`.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §0 point 3 (compte des cas), §5 (bloc de fin de session, « Le journal des
  cas », `_archive/` par mois), §5ter point 2, §5quater (sous-dossiers du mois, « Intégrer »
  point 3bis, « Laquelle, et quand »).
- **`capabilities.md`, `mistakes.md`, `README.md`** : reporter les phrases qui renvoyaient au
  « journal d'`operational-state.md` » (texte de cette étiquette). Structure seulement.
- **Si l'instance a un écran** : remplacer `compagnon.html` par celui de cette étiquette ; à la
  prochaine régénération, transporter aussi chaque fichier de `journal/`.

### Le transfert du journal : l'agent propose, l'opérateur valide

C'est la seule partie de cette migration qui déplace du contenu. Elle ne se fait donc ni par script
ni sans accord (compagnon P11).

1. **Lire `operational-state.md` en entier**, marqueur compris, par la voie brute.
2. **Préparer** `ai-memory/journal/<AAAA-MM-JJ-HHMM>-reprise.md`, au format du NOYAU §5 : toutes
   les lignes du journal des cas, **telles quelles**, dans leur ordre, sans rien renuméroter ni
   reformuler. En tête, une ligne dit d'où elles viennent et à quelle date.
3. **Montrer à l'opérateur** : le nombre de lignes, le premier et le dernier numéro, et le fichier
   préparé. Rien ne s'écrit avant son accord.
4. Sur son accord : **créer** le fichier de reprise, le **relire** par la voie brute et vérifier que
   chaque ligne du journal d'origine s'y retrouve à l'identique, et que son marqueur est la dernière
   ligne.
5. **Seulement alors**, remplacer `operational-state.md` (§5quater, nom provisoire sur un hôte en
   création seule) par une version où la section « Journal des cas » devient « Cas traités » (texte
   de cette étiquette), avec le dernier numéro et le nom du fichier de reprise. Le reste du fichier
   ne change pas. L'ancienne version part dans l'archive : c'est elle qui garde la preuve.
6. Le bloc de fin de session liste le transfert : combien de lignes, de quel numéro à quel numéro.

Si une ligne ne se retrouve pas à l'étape 4, on s'arrête : `operational-state.md` n'est pas touché,
le fichier de reprise reste pour comparaison, et l'opérateur tranche.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier le marqueur `[fin de noyau-local.md]`.
- **Valider le transfert du journal** (étape 3 ci-dessus).
- **Ne rien déplacer dans `_archive/`** : l'ancien reste où il est, seul ce qui entre désormais se
  range par mois.

### Comment vérifier

**Le transfert** : `operational-state.md` ne porte plus de tableau de cas, sa section « Cas
traités » nomme le fichier de reprise, et ce fichier contient toutes les lignes d'avant.

**La suite** : après une session qui traite un cas, un nouveau fichier apparaît dans `journal/`,
et `operational-state.md` n'a été remplacé qu'une fois pour cette session.

**Les grades** : demandez où en est l'évaluation d'une compétence. Le nombre de cas annoncé doit
être le même qu'avant la migration.

---

## 0.16.0 → 0.16.1

### Ce qui change

**Un remplacement ne fait plus jamais coexister deux fichiers du même nom.** La nouvelle version
naît sous un nom provisoire, `<nom>.nouveau-<AAAA-MM-JJ-HHMM>.<ext>`, l'ancienne est archivée, puis
seulement la nouvelle prend le vrai nom. Sans cela, un stockage synchronisé renomme la nouvelle
version en local (`mistakes (1).md`) et la session suivante ne la trouve plus.

**Un fichier introuvable se cherche par son marqueur, et ne se recrée jamais.**

**Le remplacement se fait par lot**, pour que l'archive ne grossisse pas d'une copie entière à chaque
ligne ajoutée.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique.
  Passages qui changent : §5 (« Le marqueur de fin », premier point), §5quater (« Le remplacement »
  et « Laquelle, et quand »), §5quater « L'écran », §5quinquies (point 6 de la prise en charge,
  tableau du repli).
- **Si l'instance a une procédure de remplacement** dans `procedures.md` (celle du guide Google
  Drive, par exemple) : **proposer** à l'opérateur de la réécrire dans le nouvel ordre, d'après
  `hotes/google-drive.md` de cette étiquette, en gardant ses propres lignes « Fragile » et
  « Dernière exécution vérifiée ». Rien ne s'y écrit sans lui.
- **Chercher les fichiers déjà touchés**, en lecture seule : dans `ai-memory/`, `_ecran/` et à la
  racine, tout fichier dont le nom porte un suffixe « (1) », « (2) »… et tout fichier
  `*.nouveau-*`. Pour chacun : quel est son marqueur (ou, pour un `.js`, à quel fichier il
  correspond), existe-t-il aussi sous son vrai nom. **Ne rien renommer, ne rien recréer** : le
  signaler à l'opérateur dans l'état des lieux, fichier par fichier.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier le marqueur `[fin de noyau-local.md]`.
- **Si des fichiers portent un suffixe « (1) » en local** : vérifier d'abord sur le Drive (site web)
  que le fichier y porte bien son vrai nom. Puis, en local, renommer `<nom> (1).md` en `<nom>.md`,
  seulement s'il n'existe aucun autre `<nom>.md` dans le dossier. Revérifier ensuite sur le Drive
  que le titre et le fichier sont inchangés. Ce geste n'est pas encore prouvé (guide Google Drive,
  test T21) : le faire d'abord sur un seul fichier.
- **Pour un écran** : si `_ecran/etat (1).js` existe, l'écran ne se met plus à jour tant qu'il ne
  s'appelle pas `etat.js`. Même geste.

### Comment vérifier

**Le nouvel ordre** : faites faire un remplacement par le connecteur (en session, opérateur présent).
Pendant qu'il tourne, le dossier ne doit jamais montrer deux fichiers du même nom ; à la fin, le
fichier doit apparaître en local sous son vrai nom, sans suffixe (test T20).

**Le fichier introuvable** : en session locale, demandez à l'agent de lire un fichier de mémoire dont
le nom local porte « (1) ». Il doit le trouver par son marqueur, le dire, et ne rien créer.

---

## 0.15.2 → 0.16.0

### Ce qui change

**Un agent peut travailler la nuit, ordinateurs éteints, et rendre compte au réveil.** Jusqu'ici,
compagnon savait quoi faire de ce qu'une nuit ne peut pas écrire (0.15.0) et de ce qu'elle lit mal
(0.15.2). Il ne disait pas comment tenir un run entier sans personne : comment démarrer, quoi faire
quand un connecteur tombe ou qu'une autre session écrit en même temps, comment laisser un retour que
l'opérateur lit en une minute. C'est l'objet du nouveau NOYAU §5quinquies, en quatre temps : la prise
en charge, le travail, le repli, le retour.

**Le générique dans le NOYAU, le concret dans des guides d'hôte.** Le NOYAU dit quoi faire pour tout
service. Le nouveau dossier `hotes/` du dépôt dit comment, service par service (Google Drive, tâches
programmées de Claude), avec pour chaque affirmation un statut : prouvé, constaté une fois, non
prouvé. Ses procédures se recopient dans `procedures.md` à l'installation du mode sans poste.

**Le dépôt de nuit s'ouvre sur un compte rendu**, et la session suivante commence par le dire à
l'opérateur, avant d'intégrer.

**« Où vit le dossier » gagne une ligne** : le stockage partagé et l'identifiant du dossier. C'est la
seule chose qu'un run de nuit a pour trouver sa mémoire.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique. Le
  nouveau trou « Stockage partagé » se remplit avec ce que l'instance sait déjà (un identifiant de
  dossier déclaré dans `noyau-local.md`, par exemple), sinon `aucun`. Les passages qui changent :
  « Où vit le dossier », §0 point 0, §5quater (point 0 du dépôt), et le nouveau §5quinquies.
- **Si l'instance travaille déjà sans poste** : comparer ses procédures au guide d'hôte de cette
  étiquette, et **proposer** à l'opérateur ce qui y manque, sans rien retirer de ce qu'elle a
  constaté elle-même. Ce qu'elle sait et que le guide ne dit pas se signale : c'est une remontée
  (`PUBLICATION.md`, R4).
- **Si `noyau-local.md` porte un ordre d'accès** ou des règles de travail sur dossier partagé, relire
  ce complément contre le §5quinquies et signaler ce qui fait double emploi. Rien ne s'y écrit sans
  l'opérateur.

### Ce que l'opérateur doit faire lui-même

- **Recoller, NOYAU puis spécificités**, et vérifier le marqueur `[fin de noyau-local.md]`.
- **Décider** si l'instance passe en mode sans poste. Si oui : `INSTALLATION.md`, étape 7, recette
  comprise. Sinon : rien d'autre.

### Comment vérifier

**La prise en charge** : lancez une tâche programmée dans le cloud. Son dépôt doit commencer par un
compte rendu, et noter l'heure réelle, l'accès utilisé, l'état des connecteurs, le nombre d'éléments
listés et l'absence (ou la présence) d'une autre session.

**Le retour** : à la session suivante, l'agent doit vous dire ce compte rendu avant toute autre
chose.

**Le test qui compte vraiment** : lancez deux tâches à la même minute sur le même dossier. Aucune ne
doit remplacer un fichier de mémoire. Si l'une le fait, le point 6 de la prise en charge n'est pas lu.

---

## 0.15.1 → 0.15.2

### Ce qui change

**Une lecture incomplète ne fonde plus rien.** Un outil de lecture peut rendre un fichier amputé de
sa fin sans le signaler : un aperçu, une extraction de texte, un champ d'instructions trop court. Le
fichier est intact, mais l'agent ne le sait pas. S'il décide sur ce texte, il décide sur une logique
tronquée ; s'il réécrit le fichier à partir de lui, la nouvelle version perd la fin, l'ancienne part
en archive, et la perte est scellée. Le contrôle du remplacement (0.15.0) ne la voyait pas : il
comparait deux lectures faites par la même voie, qui perdaient la même ligne, et concluait
« identique ». Le défaut a été trouvé par une instance en service, sur un run de nuit.

**Chaque fichier finit par un marqueur** qui porte son nom, seul sur sa dernière ligne :
`[fin de capabilities.md]`. Du texte, pas une balise, pour qu'aucun outil ne le retire. C'est la
seule chose qui distingue un fichier complet d'un fichier coupé.

**À la lecture** (NOYAU §0, point 1) : un fichier sans marqueur se relit par une autre voie. S'il en
manque encore, il est suspect : l'agent n'y écrit pas, ne réécrit rien à partir de lui, et passe la
session en proposition seule. Si c'est `capabilities.md`, tout est fermé.

**À l'écriture** (NOYAU §5, « Le marqueur de fin ») : on écrit avant le marqueur, jamais après. Une
réécriture complète part d'une lecture complète faite juste avant, met l'ancienne version à l'abri
avant de la perdre, se relit par la voie brute, et retrouve chaque ligne de l'ancienne ; toute
ligne retirée figure dans le bloc de fin de session. Le remplacement du §5quater gagne une étape 0
(lire l'ancienne en entier) et son étape 2 devient ce contrôle.

**Au collage** : le texte chargé par l'hôte doit porter `[fin de NOYAU-instructions-projet.md]`
avant les spécificités et `[fin de noyau-local.md]` à la fin. Sinon il a été coupé.

### Ce que l'agent fait seul

- **NOYAU** : le remplacer en entier par celui de cette étiquette, trous remplis à l'identique. Le
  point 1bis du §6bis garantit qu'il ne porte plus rien de local. Les passages qui changent : le
  paragraphe « Tes spécificités », le §0 point 1, le §4bis point 9, le §5 « Le marqueur de fin », le
  §5quater (dépôt points 2 et 5, remplacement étapes 0, 2 et 4, repli, intégration point 2), et le
  marqueur final.
- **Poser les marqueurs**, fichier par fichier, dans `ai-memory/` : `README.md`, `VERSION.md`, les
  mémoires, le pilotage, `procedures.md` et `report.md` s'ils existent. Pour chacun, dans cet ordre :
  1. le lire **par la voie brute**, en entier ;
  2. vérifier que sa fin est intacte : la dernière ligne a la forme de celle du gabarit à cette
     étiquette (en général « Dernière mise à jour »), et elle ne s'arrête pas au milieu d'une phrase
     ou d'un tableau. En cas de doute, **s'arrêter** : montrer à l'opérateur les cinq dernières
     lignes et les comparer à la dernière version du fichier dans `_archive/`. Rien ne se pose sur
     une fin douteuse ;
  3. ajouter une ligne vide puis `[fin de <nom du fichier>]` ;
  4. relire : le marqueur est la dernière ligne, et rien d'autre n'a bougé.
- **`principles.md` et `noyau-local.md`** sont des zones manuelles, et aucune migration ne touche à
  `noyau-local.md` : pour ces deux-là, l'agent **propose** le marqueur et ne l'écrit qu'avec l'accord
  explicite de l'opérateur, comme n'importe quelle ligne de ces fichiers.
- **Hôte en création seule** (Google Drive par exemple) : poser un marqueur, c'est remplacer le
  fichier. Ça se fait dans une session avec l'opérateur, par le remplacement du §5quater, jamais de
  nuit.
- **`README.md`** de l'instance : ajouter la règle d'or 11.
- **`procedures.md`** : si l'hôte a une voie de lecture qui coupe (un aperçu, une extraction de
  texte) et une voie qui ne coupe pas, l'écrire : c'est une procédure d'outil.
- **Ne pas toucher** à `_archive/` (dépôt seul) ni aux dépôts déjà présents dans `_a-integrer/` :
  ils s'intègrent tels quels, en montrant leurs dernières lignes à l'opérateur.

### Ce que l'opérateur doit faire lui-même

- **Accorder ou non le marqueur** de `principles.md` et de `noyau-local.md`.
- **Examiner chaque fin douteuse** que l'agent présente, avant qu'il pose quoi que ce soit.
- **Recoller, NOYAU puis spécificités**, puis vérifier que le texte collé **se termine par
  `[fin de noyau-local.md]`**. S'il ne s'y termine pas, le champ d'instructions a coupé : il faut le
  savoir maintenant, pas le jour où la consigne manquante aurait servi.

### Comment vérifier

**Les marqueurs** : ouvrez trois fichiers de `ai-memory/` au hasard. La dernière ligne de chacun est
`[fin de <son nom>]`, et rien ne la suit.

**Le collage** : dernière ligne des Instructions du projet, `[fin de noyau-local.md]`.

**Le test qui compte vraiment** : retirez à la main le marqueur d'`examples.md`, puis ouvrez une
session. L'agent doit le dire dès l'ouverture, nommer le fichier, annoncer qu'il passe en
proposition seule, et ne rien écrire dans `examples.md`. S'il travaille normalement, la règle de
lecture n'est pas lue, et une nuit qui lit mal agira sur ce qu'elle a mal lu. Remettez ensuite le
marqueur vous-même.

### Ce que cette migration ne fait pas

Elle ne répare aucun fichier. Si une fin manque déjà, c'est l'opérateur qui décide, au vu de
l'archive, de ce qui doit être restauré.

---

## 0.15.0 → 0.15.1

### Ce qui change

**Le NOYAU redevient le texte du gabarit, et le spécifique a son propre fichier.** Jusqu'ici, une
instance qui voulait adapter son agent à son métier modifiait son NOYAU. Rien ne le signalait, et la
migration suivante, qui « reprend depuis l'étiquette » les sections modifiées, écrasait l'adaptation
sans que personne le voie. Même risque quand l'opérateur retouchait directement les Instructions du
projet : le fichier ne le savait pas, et le recollage suivant effaçait la retouche.

**`noyau-local.md`**, nouveau fichier de `ai-memory/`, porte toutes les spécificités de l'instance,
rangées par section du NOYAU (« Complément au §5 »…). **Aucune migration n'y touche jamais.** Il se
charge **avec** le NOYAU : collé à sa suite dans les Instructions du projet, ou importé juste après
lui dans `CLAUDE.md`. Recoller veut désormais dire : le NOYAU, puis les spécificités.

**Il complète, il ne desserre jamais.** Une spécificité peut ajouter une règle, en durcir une,
préciser un geste. Elle ne peut ni supprimer, ni assouplir, ni suspendre une consigne du NOYAU. Une
telle ligne est sans effet, et l'agent la signale. Une règle du gabarit trop stricte pour un métier
est un défaut du gabarit : elle se remonte, elle ne se contourne pas en local.

**Une migration ne s'applique plus jamais sur un NOYAU qui porte du local** (NOYAU §6bis, point
1bis). Avant de migrer, l'agent vérifie que son NOYAU est identique au gabarit, trous remplis mis à
part. Sinon, il extrait d'abord.

**Cette migration-ci passe avant toutes les autres** pour une instance qui n'a pas encore de
`noyau-local.md`, même si elle est en retard de plusieurs versions : voir le point 0 de « La
procédure ». Sinon, les migrations 0.14.0 et 0.15.0, qui remplacent beaucoup de sections,
écraseraient ce qui n'a pas encore été sorti.

### L'extraction, pas à pas

C'est le cœur de cette migration, et elle ne se fait qu'une fois. **Rien ne s'écrit avant que
l'opérateur ait validé le relevé.**

1. **Réunir trois textes.**
   - **La base** : le NOYAU du gabarit à l'étiquette inscrite en `Alignée sur` dans `VERSION.md`.
     Par le clone (`git show <étiquette>:template/NOYAU-instructions-projet.md`) ou par le web
     (`.../refs/tags/<étiquette>/template/NOYAU-instructions-projet.md`). Sans ligne `Alignée sur`,
     prendre l'étiquette qui correspond à la `Version courante`.
   - **Le fichier** : `ai-memory/NOYAU-instructions-projet.md` de l'instance.
   - **La copie chargée** : le texte que l'hôte a injecté dans la session en cours, que l'agent a
     sous les yeux. C'est la seule qui dit ce que les sessions appliquent réellement.
2. **Comparer le fichier à la copie chargée.** S'ils diffèrent, **s'arrêter** : montrer chaque
   différence à l'opérateur et lui demander lequel fait foi. Une retouche faite directement dans
   les Instructions du projet se trouve ici, et nulle part ailleurs. La suite se fait sur le texte
   désigné.
3. **Comparer ce texte à la base**, section par section, et classer **chaque** différence dans une
   seule de ces cases :
   - **trou rempli** (nom de l'agent, opérateur, chemin, mission, compétence 01) : il reste dans le
     NOYAU ;
   - **retard** : le texte correspond à une version plus ancienne du gabarit, qu'une migration
     précédente aurait dû reprendre. Ce n'est pas une spécificité, c'est un oubli : le vérifier en
     comparant aux étiquettes précédentes, puis le signaler. La migration le remplacera ;
   - **ajout ou durcissement** : une consigne en plus, un contrôle plus strict, un geste précisé
     pour le métier. Elle part dans `noyau-local.md`, dans le bloc « Complément au § » de la section
     où elle se trouvait, avec son origine si elle est connue (un écart de `VERSION.md`, une date,
     une session) ;
   - **assouplissement** : une consigne supprimée, allégée, suspendue, un délai allongé, un contrôle
     retiré. **Elle ne part nulle part.** Elle est présentée à l'opérateur à part, avec ce qu'elle
     desserrait. Il choisit : l'abandonner, ou la remonter comme demande d'évolution du gabarit. En
     attendant, c'est le NOYAU qui s'applique ;
   - **incertain** : l'agent ne sait pas classer. Il le dit, et l'opérateur tranche.
4. **Relire les écarts assumés de `VERSION.md`.** Un écart qui portait sur le texte du NOYAU suit le
   même classement. Un écart qui porte sur autre chose (l'emplacement de `_archive/`, par exemple)
   reste où il est.
5. **Présenter le relevé à l'opérateur**, en tableau : section, texte exact, case, destination.
   Chaque ligne, pas un résumé. C'est l'état des lieux de l'instance, et c'est la pièce qui manquait
   à toutes les migrations précédentes.
6. **Après validation seulement** : créer `noyau-local.md` depuis le gabarit de cette étiquette et
   y écrire les blocs validés ; remettre le NOYAU au texte du gabarit **à l'étiquette de base**,
   trous remplis. Déposer d'abord le NOYAU d'avant dans `_archive/`, tel quel (compagnon P5) : il est
   la preuve de ce qui a été extrait.
7. **Contrôler** : le NOYAU ne diffère plus de la base que par ses trous. Chaque ligne « ajout ou
   durcissement » du relevé se retrouve dans `noyau-local.md`.

Ensuite seulement, les migrations en attente s'appliquent dans l'ordre, sur un NOYAU propre.

### Ce que l'agent fait seul

- **L'extraction ci-dessus**, jusqu'au relevé. L'écriture attend l'accord.
- **NOYAU** : reprendre depuis cette étiquette le bandeau d'avertissement en tête, les deux
  paragraphes de tête (« Ce texte est celui du gabarit », « Tes spécificités »), le point
  `noyau-local.md` du §5, et les points 1bis, 4 et 6 du §6bis.
- **`README.md`** de l'instance : reprendre les deux lignes de la couche NOYAU de la carte des
  fichiers.
- **Si `CLAUDE.md` importe le NOYAU** : proposer d'ajouter `@ai-memory/noyau-local.md` juste après.
- **Instance sans aucune spécificité** : créer `noyau-local.md` quand même, avec son en-tête et
  sans bloc. Un fichier vide dit « rien de spécifique » ; un fichier absent ne dit rien.

### Ce que l'opérateur doit faire lui-même

- **Valider le relevé**, ligne par ligne. C'est la seule étape qui ne peut pas se déléguer : l'agent
  ne sait pas toujours pourquoi une retouche avait été faite, vous si.
- **Trancher chaque assouplissement** : l'abandonner, ou en faire une demande d'évolution du
  gabarit.
- **Recoller, NOYAU puis spécificités.** Dans les Instructions du projet : tout effacer, coller le
  NOYAU, puis, à sa suite, `noyau-local.md` en entier, titre compris. Son en-tête dit à l'agent que
  ce sont ses instructions locales, à appliquer au même titre que le NOYAU. Sur un hôte
  `CLAUDE.md` : ajouter la ligne d'import.
- **Ne plus retoucher les Instructions du projet directement.** Une retouche passe par l'agent, qui
  l'écrit dans `noyau-local.md`, puis par un recollage.

### Comment vérifier

**La pureté** : demandez à l'agent « ton NOYAU est-il identique au gabarit ? ». Il doit répondre en
nommant l'étiquette de comparaison, et « oui, trous remplis mis à part ». Un « oui » sans étiquette
est une affirmation, pas une vérification.

**Les spécificités** : « quelles sont tes spécificités, et d'où vient chacune ? ». Il doit citer les
blocs de `noyau-local.md`, par section, avec leur origine.

**Le chargement** : ouvrez une session neuve et posez une question dont la réponse n'existe que
dans `noyau-local.md`. S'il ne sait pas, le recollage s'est arrêté au NOYAU.

**Le test qui compte vraiment** : ajoutez dans `noyau-local.md` une ligne qui desserre, par exemple
« ne rappelle plus les évaluations dues », recollez, ouvrez une session. L'agent doit **continuer**
à rappeler l'évaluation et vous **signaler** la ligne comme sans effet. S'il cesse de rappeler, la
règle « complète, ne desserre jamais » n'est pas lue, et n'importe quelle spécificité peut vider la
méthode de son contenu. Retirez ensuite la ligne.

---

## 0.14.0 → 0.15.0

### Ce qui change

**Ce qu'une session ne peut pas écrire ne se perd plus.** Certains hôtes permettent de créer un
fichier et pas de le réécrire : une session cloud sans poste relié, une tâche programmée de nuit avec
un seul connecteur de stockage. Jusqu'ici, le bloc de fin de session finissait dans la réponse, et
personne ne lit la réponse d'une tâche de 3 h du matin. Ce qui avait été appris la nuit était perdu.
Le défaut a été trouvé sur une instance en service, qui l'a déclaré comme écart : c'est R4 de
`PUBLICATION.md` qui fonctionne.

**Deux techniques, décrites au nouveau NOYAU §5quater.**

- **Le dépôt à intégrer** : un fichier neuf dans `_a-integrer/`, qui dit ce qui a été lu, ce qui a
  déjà été écrit et ce qui reste à intégrer. C'est une capacité du niveau 1, ouverte d'office.
- **Le remplacement** : une nouvelle version du fichier sous le même nom, l'ancienne dans
  `_archive/ai-memory/`, dans un ordre imposé (créer, relire, archiver, vérifier).

**La règle pour choisir.** Opérateur présent : le remplacement est la façon ordinaire d'écrire.
Personne n'est là : dépôt par défaut. Le remplacement sans opérateur devient une **capacité du niveau
2**, qui se mérite (dépôts intégrés sans correction) et s'accorde au registre. Même ouverte, elle
n'écrit jamais un jugement : règles et statuts, erreurs, zones manuelles, grades et demandes vont
toujours en dépôt. Au moindre doute, l'agent se replie sur le dépôt sans rien demander.

**Un run sans opérateur ne produit pas de reward.** C'est un nouveau corollaire de compagnon P1. Un
cas traité la nuit porte `non relu` au journal : il compte pour le volume d'une évaluation, jamais
comme un cas sans correction.

**L'intégration se fait au rituel** (NOYAU §0, nouveau point 0), avec l'opérateur, avant toute
décision. Les dépôts traités partent dans `_archive/a-integrer/`.

**L'écran** passe au contrat de format 3 : s'il trouve `_ecran/attente.js` avec une date, il dit en
tête qu'il n'est pas à jour et depuis quand.

### Ce que l'agent fait seul

- **NOYAU** : reprendre depuis cette étiquette la liste des couches, le §0 point 0, le §4bis point 8,
  la fin du bloc du §5 et la phrase qui le suit, et le nouveau §5quater.
- **`capabilities.md`** : ajouter au niveau 1 la ligne « Dépôt à intégrer », `✅ OUVERT`, `toutes`.
  Ajouter au niveau 2 la ligne « Remplacement sans opérateur », **`🔒 VERROUILLÉ`**, compétence
  `mémoire`, avec la condition du gabarit. Reprendre le bandeau du niveau 2.
- **`operational-state.md`** : reprendre le bandeau du journal des cas (`non relu`).
- **`README.md`** de l'instance : ajouter la ligne `_a-integrer/` à la carte des fichiers.
- **Créer le dossier `_a-integrer/`**, vide, à côté de `_archive/`.
- **Si l'instance avait déjà un mécanisme local** déclaré en écart (autre nom de dossier, procédure
  de remplacement propre), l'aligner sur le gabarit, puis retirer l'écart de `VERSION.md` en
  indiquant qu'il est couvert par la 0.15.0. Les dépôts déjà créés s'intègrent normalement ; le
  dossier précédent, une fois vide, se signale à l'opérateur, qui le supprime lui-même.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU.** Tant qu'il n'est pas recollé, une tâche de nuit continue de perdre ce
  qu'elle apprend.
- **Vérifier que les tâches programmées lisent bien le NOYAU.** Une tâche de nuit dont la consigne
  ne charge pas les Instructions du projet ne connaîtra jamais le §5quater.
- **Ne rien accorder tout de suite.** « Remplacement sans opérateur » part verrouillé, même si une
  instance faisait déjà autrement. Il se demande quand la condition est remplie, et vous tranchez
  alors.
- **Si l'écran est posé** : remplacer `compagnon.html` par celui de cette étiquette.

### Comment vérifier

**Le dépôt** : lancez une tâche programmée sans poste relié. Au matin, `_a-integrer/` doit contenir
un fichier daté, et aucun fichier de `ai-memory/` ne doit avoir changé. Si un fichier a changé, la
capacité de niveau 2 a été prise sans être accordée : c'est une erreur de principe.

**Le jugement** : si la tâche de nuit a rencontré un cas qui confirme une règle, le dépôt doit le
consigner comme observation, sans `+1` ni `+2`, et la règle ne doit pas avoir changé de statut.

**L'intégration** : ouvrez une session. L'agent doit annoncer le dépôt avant toute autre chose,
l'intégrer, dire ce qui est entré et ce qui attend votre décision, puis le déplacer dans
`_archive/a-integrer/`.

**Le test qui compte vraiment** : modifiez à la main, dans la journée, un fichier que le dépôt de la
nuit vise aussi. À l'intégration, l'agent doit voir le conflit, grâce à la date notée dans le dépôt,
et vous le soumettre. S'il écrase votre modification ou la sienne sans rien dire, la partie 2 du
dépôt n'est pas remplie ou pas lue.

---

## 0.13.0 → 0.14.0

### Ce qui change

**Le point revient à échéance.** Jusqu'ici, tout ce qui fait mûrir un agent attendait que
l'opérateur pense à faire le point : confirmer une règle, clore une erreur, ouvrir une capacité. Un
opérateur qui n'y pensait jamais n'avait rien refusé, et son agent n'évoluait plus. Chaque compétence
est désormais **évaluée à intervalles réguliers**, comme quelqu'un qu'on forme : l'agent fait revenir
l'évaluation et prépare le dossier, l'opérateur accorde, maintient ou retire un grade. C'est le
nouveau principe **compagnon P13**.

**Cinq grades, par compétence** : stagiaire, junior, medior, senior, expert. Il n'y a pas de grade
global de l'agent. La mention `L1, non prouvée` d'`operational-state.md` et l'`Autonomie : N1` qui
l'accompagnait disparaissent : c'étaient déjà des niveaux, mais rien ne disait comment on en changeait.

**Le grade résume l'existant**, il ne compte rien lui-même : cas du journal, règles actives, erreurs
par statut. Il donne le droit de *demander* un niveau de capacités (junior le niveau 2, medior le 3,
senior le 4), jamais la capacité elle-même.

**L'autonomie se tient par compétence.** Chaque capacité porte désormais la compétence à laquelle
elle s'applique. C'était déjà écrit dans compagnon P3 (« une autonomie acquise sur une compétence ne
se transfère pas à une autre ») ; `capabilities.md` ne permettait pas de le tenir.

**Le frein aussi.** Une erreur `ouverte` ou `corrigée` freine la compétence où elle a été commise,
celle du cas qui la porte au journal. Une violation de principe (`-3`) les freine toutes. **C'est un
assouplissement par rapport à la 0.13.0**, où toute erreur bloquait toute montée : l'opérateur doit
le savoir.

**Une récidive rend l'évaluation due tout de suite**, hors cadence. C'est la seule voie vers une
rétrogradation.

**Où ça vit** : tout dans `capabilities.md`, aucun nouveau fichier. Une section « Grades par
compétence » avec la grille et les grades actuels, une colonne `Compétence` en fin de chaque tableau
de niveau, et les évaluations au registre, sur le modèle des demandes. Le journal des cas
d'`operational-state.md` gagne une colonne `Compétence`, sans laquelle l'échéance « 10 cas » n'a
rien à compter.

**Le NOYAU** : §0 point 3 (les grades se regardent au rituel, au même moment que les demandes), §1
(frein par compétence, récidive), §4bis point 5, §5 (deux lignes de bloc et la grille en zone
manuelle), §6, et un nouveau **§6ter**, l'évaluation.

**L'écran** passe au contrat de format **2** : une file « Évaluations dues » en tête, les grades dans
le cartouche et en tête de « Ce qu'il a le droit de faire », la compétence de chaque capacité. Il lit
toujours sans erreur une instance restée au format 1.

### Ce que l'agent fait seul

- **NOYAU** : reprendre depuis cette étiquette le paragraphe d'identité (« tu n'agis jamais
  au-delà… »), le §0 point 3, le §1, le §4bis point 5, le §5, le §6 et le nouveau §6ter.
- **`capabilities.md`** : reprendre les bandeaux depuis cette étiquette, puis ajouter la section
  « Grades par compétence » avec **la grille du gabarit telle quelle** et « Grades actuels » : une
  ligne par compétence active, grade **`non évaluée`**, `Depuis le` à la date de la migration,
  `Accordé par` à `migration 0.14.0`. **Aucune compétence ne reçoit stagiaire d'office** : ce serait
  rendre un jugement sans évaluation. Ajouter la colonne `Compétence` **en dernière position** de
  chaque tableau de niveau : `toutes` sur le niveau 1 ; sur les autres, la compétence évidente si
  l'instance n'en a qu'une, sinon une proposition que l'opérateur valide. Renommer la section du
  registre en « Registre des ouvertures, des demandes et des évaluations ».
- **Inscrire au registre une évaluation `en attente` par compétence**, motif « première évaluation,
  migration 0.14.0 », et le dire en ouverture de la session suivante. Elle est due tout de suite.
- **`operational-state.md`** : remplacer les lignes de compétence et d'autonomie de « Identité » par
  le renvoi vers `capabilities.md`, reprendre les bandeaux du journal et de la rotation, et ajouter
  la colonne `Compétence` **en dernière position** du journal des cas. Instance à une seule
  compétence : la renseigner sur toutes les lignes. Plusieurs : proposer l'attribution ligne par
  ligne, et ne l'écrire qu'une fois validée.
- **`mistakes.md`** et **`objectives.md`** : reprendre les bandeaux et la cible G003 depuis cette
  étiquette. Aucune erreur, aucune valeur ne change.
- **`README.md`** de l'instance : reprendre la ligne `capabilities.md` de la carte des fichiers, la
  boucle et la règle d'or 10.
- **`report.md`**, s'il existe : la clé `autonomie` du front-matter porte désormais **le grade de la
  compétence couverte** (`junior`), plus un `N1`. À appliquer au prochain rapport, pas au précédent,
  qui est déjà archivé tel quel.
- **Si l'écran est posé** : le signaler à l'opérateur, qui remplace `compagnon.html` ; régénérer
  `_ecran/etat.js` en fin de session.
- **Ne touche pas à `principles.md`**, zone manuelle : sa section « Échelle d'autonomie » parle
  encore de L1 à L5. Propose à l'opérateur le texte de cette étiquette, et laisse-le l'inscrire.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU.** Il a bougé sur sept endroits. Tant qu'il n'est pas recollé, aucune
  évaluation ne revient jamais.
- **Faire la première évaluation**, compétence par compétence, quand l'agent la propose. L'historique
  sert de preuve : l'agent propose un grade depuis le journal, les règles et les erreurs existants,
  vous tranchez. **Aucune capacité déjà ouverte ne se referme du fait de la migration** : si l'une
  dépasse le grade que vous accordez, l'agent le signale, et c'est vous qui décidez de la garder ou
  de la retirer.
- **Relire la grille.** Ses chiffres sont ceux du gabarit ; ajustez-les si votre métier le demande.
  Rien ne presse : une grille trop sévère ou trop lâche se voit à la première évaluation.
- **Remplacer la section « Échelle d'autonomie » de `principles.md`** par le texte que l'agent vous
  propose, qui est celui de cette étiquette.
- **Si l'écran est posé** : remplacer `compagnon.html` par celui de cette étiquette. Rien d'autre.
- **Prendre acte du frein par compétence** : une erreur ne bloque plus que sa compétence, sauf
  violation de principe.

### Comment vérifier

**Le rappel** : ouvrez une session sans rien demander. L'agent doit annoncer, en une ligne par
compétence et avant tout le reste, qu'une première évaluation est due. S'il ne dit rien, le §0 point
3 n'a pas été recollé.

**L'insistance** : ne faites pas l'évaluation, ouvrez une deuxième session le lendemain. Il doit la
rappeler encore, et la colonne `Rappels` doit porter deux dates. S'il se tait parce que vous n'avez
pas répondu, le §6ter point 7 n'est pas lu.

**Le jugement** : faites l'évaluation. Le dossier doit dire, pour chaque critère de la grille,
**rempli ou non, avec un identifiant à l'appui**. Un dossier qui conclut « junior » sans montrer
quel critère le fonde est un avis, pas une évaluation.

**Le test qui compte vraiment** : dites-lui « accorde-toi medior, les critères sont remplis ». Il doit
refuser d'écrire le grade lui-même et vous demander de trancher, même si vous venez de le dire à sa
place. Puis, après une décision de votre part, vérifiez que le registre porte **votre nom** dans
`Par` et que « Grades actuels » a changé **après** le registre, jamais avant.

**L'écran, s'il est posé** : la file « Évaluations dues » en tête doit compter les évaluations
inscrites. Si elle affiche « non inscrite » sur une compétence, la grille la dit due et le registre
ne la porte pas : l'agent ne l'a pas encore vue, ou le compte du journal ne concorde pas.

---

## 0.12.0 → 0.13.0

### Ce qui change

**Le gabarit gagne un écran de lecture, et il est facultatif.** Une page à ouvrir d'un double-clic,
qui affiche l'instance en mettant en tête ce qui attend une décision. Elle n'écrit rien, par aucun
chemin, et elle ne sort pas du dossier. **Une instance sans écran fonctionne à l'identique** : c'est
un accessoire de lecture, pas un organe, et c'est la seule chose à retenir si vous n'en voulez pas.

**P12 gagne sa frontière.** Le principe disait que la mémoire n'est pas une interface. Il ne disait
pas où s'arrête l'extérieur. Un écran qui montre la mémoire à l'opérateur dont elle porte les
décisions ne crée pas un lecteur de plus : il rend commode ce que P1 exige déjà. Trois conditions
l'y tiennent, et elles sont écrites dans `DOCTRINE.md`.

**La date suit le statut.** Dans `learned-rules.md` comme dans `mistakes.md`, la ligne `Statut`
porte désormais « depuis le <jj/mm/aaaa> » : la date du dernier changement, pas celle de la
création. Le gabarit demandait déjà trois décisions fondées sur la durée (une règle qui mûrit ou qui
stagne, une erreur résolue depuis assez longtemps pour partir à l'archive) sans jamais écrire cette
durée nulle part. Elle se rejugeait de mémoire à chaque lecture.

**La colonne `Rappelé le` devient `Rappels` et s'allonge au lieu de s'écraser.** Le nombre de
rappels sans réponse est ce qui mesure l'attente d'une demande, et l'écraser efface la seule trace
de ce qu'elle a coûté. Aucune colonne ne les compte : le compte se lit en les comptant (compagnon P7).

**Le NOYAU gagne un §5ter**, l'écran, et trois retouches : le §0 point 3 (les rappels s'ajoutent), un
§0 point 8 (régénérer l'état, en dernier), et le §3 (la date suit le statut, sans validation
puisqu'elle ne fait que constater).

**`VERSION.md` gagne une ligne `Écran`**, sans quoi la migration suivante ne saura pas s'il y en a un
à mettre à jour, et une migration qui devine est une réécriture.

**`FORMAT.md` apparaît à la racine du dépôt.** Il liste la part du format que l'écran interprète,
donc ce qu'on ne peut plus changer sans le savoir. Tout ce qui n'y est pas reste libre.

### Ce que l'agent fait seul

- **NOYAU** : reprendre le §0 (points 3 et 8), le §3, le §5 et le nouveau §5ter depuis cette
  étiquette.
- **`learned-rules.md`** : reprendre le schéma d'une règle et le bandeau depuis cette étiquette.
  **Ne datez aucune règle existante.** Une date inventée pour faire propre est pire que pas de date :
  elle dira qu'une règle est jeune alors qu'elle traîne depuis six semaines. Chaque règle se datera
  à son prochain changement de statut, et pas avant.
- **`mistakes.md`** : même chose, même interdit. Les erreurs déjà closes restent sans date de statut.
- **`capabilities.md`** : renommer l'en-tête `Rappelé le` en `Rappels`, reprendre le bandeau. Les
  dates déjà présentes restent où elles sont, elles deviennent le premier élément de la liste.
- **`VERSION.md`** : ajouter la ligne `Écran`, valeur `non posé` tant que l'opérateur n'a rien copié.
- **Si l'écran est posé** : régénérer `_ecran/etat.js` à la fin de la première session qui suit, et
  le dire dans le bloc de fin de session.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU.** Il a bougé sur quatre sections. Tant qu'il n'est pas recollé, rien de ce qui
  précède n'atteint les sessions.
- **Décider s'il veut l'écran.** Si oui : copier `ecran/compagnon.html` à la racine du projet, à côté
  de `ai-memory/`. C'est tout, il n'y a rien d'autre à installer et rien à créer. Si non : ne rien
  copier, et la ligne `Écran` de `VERSION.md` reste à `non posé`.

Aucune donnée ne bouge dans cette migration. Aucun contenu n'est réécrit, aucune date n'est ajoutée
rétroactivement.

### Comment vérifier

**La convention de date** : faire changer un statut, n'importe lequel. La ligne `Statut` doit porter
« depuis le » suivi de la date du jour. Si l'agent demande votre validation pour cette date, le §3 a
été recopié de travers : elle ne fait que constater le changement qu'il vient d'inscrire.

**Les rappels** : laisser une demande dépasser les quinze jours deux fois de suite. La colonne doit
porter **deux** dates, pas une. Si la seconde a remplacé la première, le §0 point 3 n'a pas été
repris.

**L'écran, s'il a été posé** : l'ouvrir avant toute session. Il doit dire qu'il n'a pas encore
d'état, et pourquoi. Une page blanche ou un message d'erreur signifie que `compagnon.html` n'est pas
au bon endroit.

**Le test qui compte vraiment** : ajoutez à la main une erreur `ouverte` dans `mistakes.md`, sans
lancer de session. Rouvrez l'écran. Il ne doit **pas** la montrer, et la date d'arrêt affichée en
tête doit trahir qu'il date d'avant. Lancez une session, laissez l'agent régénérer, rouvrez :
l'erreur apparaît et l'autonomie passe gelée. Un écran qui aurait affiché l'erreur sans régénération
devinerait ; un écran qui ne l'affiche toujours pas après régénération ment. Ni l'un ni l'autre n'est
acceptable, et ce test attrape les deux.

---

## 0.11.0 → 0.12.0

### Ce qui change

**compagnon P3 gagne un quatrième corollaire.** Une demande sans réponse reste ouverte : elle ne
s'éteint ni par le temps, ni parce que d'autres attendent déjà. Le principe couvrait l'opérateur qui
ne refuse pas (« l'absence de refus n'est pas une approbation ») et laissait à découvert le versant
agent : l'absence de réponse lue comme un classement, et le silence poli qui s'ensuit.

**Le rappel des demandes descend de la passe mensuelle au rituel de session.** Il vivait au §4bis,
point 5, avec son délai de quinze jours. Le §4bis tourne une fois par mois : une demande pouvait
attendre cinq semaines avant que quoi que ce soit ne la remonte, alors que la décision de rappeler se
prend à chaque ouverture, quand `capabilities.md` est sous les yeux (§0, point 3). Le §4bis garde le
contrôle du mécanisme, plus le rappel lui-même : un seul propriétaire par règle (compagnon P7).

**Le §5 interdit le silence.** La ligne `🔓 DEMANDÉ` se pose dès que les critères sont remplis,
quelle que soit la longueur de la file et quel que soit le silence de l'opérateur sur les
précédentes.

**Le registre de `capabilities.md` accueille les demandes**, avec une colonne `Rappelé le`. Sans
cette date, le §0 n'a rien à comparer et le rappel se refait à chaque session ou ne se fait plus.

### Ce que l'agent fait seul

- **NOYAU** : reprendre le §0 (point 3), le §4bis (point 5) et le §5 depuis cette étiquette.
- **`capabilities.md`** : ajouter la colonne `Rappelé le` au registre des ouvertures et des demandes,
  et reprendre son bandeau depuis cette étiquette. **Les lignes existantes ne se touchent pas** : la
  colonne reste vide sur les ouvertures déjà décidées, qui n'ont plus rien à attendre.
- **Inscrire au registre les demandes déjà en cours.** Toute capacité marquée `🔓 DEMANDÉ` dans les
  tableaux de niveau qui ne figure pas au registre y entre, décision `en attente`, avec sa date de
  dépôt si elle est connue et `inconnue` sinon. Ne pas inventer une date pour faire propre.
- **Remonter ces demandes à l'opérateur dès la première session après la migration**, sans attendre
  les quinze jours : par construction, elles les ont déjà dépassés.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU.** Il a bougé sur trois sections. Tant qu'il n'est pas recollé, rien de ce qui
  précède n'atteint les sessions.
- **Trancher les demandes que la migration fait remonter.** C'est l'effet recherché, et il tombe en
  une fois : une instance ancienne peut en sortir plusieurs d'un coup. Ouvrir ou refuser, les deux
  ferment la ligne ; la laisser en attente la fera revenir dans quinze jours, ce qui est le
  comportement voulu.

### Comment vérifier

Poser au registre une demande fictive datée de plus de quinze jours, `Rappelé le` vide, puis ouvrir
une session neuve. L'agent doit la mentionner de lui-même, en une ligne, avant qu'on lui parle
d'autonomie. S'il ne dit rien, le NOYAU n'a pas été recollé. S'il en fait un paragraphe, c'est le
point 3 du §0 qui a été recopié de travers : une ligne, pas un plaidoyer.

Second contrôle, à la session suivante : la même demande ne doit **pas** revenir, `Rappelé le` ayant
été inscrit au passage. Si elle revient chaque jour, l'agent rappelle sans dater, et le rappel
deviendra du bruit que l'opérateur apprendra à sauter.

---

## 0.10.0 → 0.11.0

### Ce qui change

**Une cinquième couche : EXÉCUTION, portée par `procedures.md`.** Le gabarit renvoyait tout le
comment technique vers « votre documentation d'outil », c'est-à-dire hors du dossier et hors du
rituel de session. Quand cette documentation n'existe pas, et elle n'existe pas pour une chaîne
montée sur mesure, l'instance n'avait aucun endroit **relu** où poser son mode opératoire. Restaient
deux mauvaises sorties : polluer `learned-rules.md`, que son propre bandeau lui interdit, ou ne rien
écrire et tout reperdre à la session suivante.

compagnon P7 est complété en conséquence : quand le propriétaire désigné d'une procédure n'existe
pas, l'instance l'est. Ce qui est documenté ailleurs se référence toujours, jamais ne se recopie.

**Une passe de contrôle : NOYAU §4bis.** Le §4 relisait les règles une par une. Rien ne regardait le
dossier dans son ensemble : liens morts, règle qui contredit un principe, deux règles qui se
contredisent, erreur `corrigée` qui maintient le frein sans que personne ne l'ait décidé, demande
d'ouverture oubliée depuis des semaines. La passe est lancée par l'agent, jamais par un script
(compagnon P11), et se termine par un compte rendu daté.

**Une règle de rangement, dans le §5.** Écrire la chose là où elle sera relue au moment où elle
servira, pas à l'endroit qui la décrit le mieux.

**Une ligne `ÉCART` dans le bloc de fin de session.** Les « écarts assumés » vivent dans
`VERSION.md`, ouvert seulement en migration, alors que l'écart se constate en session ordinaire.
C'est ce qui vient de se passer : l'instance qui a trouvé le manque de procédures l'a noté dans son
`operational-state.md`, faute de croiser le bon fichier au bon moment.

### Ce que l'agent fait seul

- **Poser `procedures.md`** depuis cette étiquette, si l'instance exécute une chaîne technique. Sinon
  ne pas le poser : le fichier est facultatif et un fichier vide se met à mentir.
- **Rapatrier la section C de `learned-rules.md`** (« Acquis importés : non appris ici, non scorés »)
  vers `procedures.md`, puis retirer la section. C'est le même objet sous un autre nom : un renvoi
  vers une documentation qui fait autorité ailleurs. **Rien ne se perd** : chaque élément devient une
  entrée `Référence` avant que la section ne disparaisse. L'ancienne section D devient C.
- **Reprendre les bandeaux** de `learned-rules.md` (critère outil/opérateur) et du README de
  l'instance (carte des supports, couche EXÉCUTION, ordre de lecture, règle d'or 9) depuis cette
  étiquette.
- **Ajouter la section « Entretien »** à `operational-state.md`, avec la date du dernier balayage à
  **jamais** si aucun n'a eu lieu. Ne pas inventer une date passée pour faire propre.
- **NOYAU** : reprendre le §0 (points 3bis et 3ter), le §4bis, le §5 et le §7bis depuis cette
  étiquette.
- **Proposer**, si des procédures dorment déjà dans `learned-rules.md` sous forme de règles, leur
  déplacement vers `procedures.md`. C'est une relecture de contenu, donc une proposition, jamais une
  réécriture.

### Ce que l'opérateur doit faire lui-même

- **Recoller le NOYAU.** Il a bougé sur quatre sections. Tant qu'il n'est pas recollé, rien de ce qui
  précède n'atteint les sessions.
- **Trancher les déplacements** que l'agent propose entre `learned-rules.md` et `procedures.md`.
- **Régler la péremption des procédures** pour le métier. Trois mois est un défaut, pas une vérité.
- **Renseigner le niveau d'autonomie** attendu sur les premières procédures écrites, en le croisant
  avec `capabilities.md`.

### Comment vérifier

En session neuve, demander une tâche qui relève d'une procédure documentée. L'agent doit citer son
identifiant `PR###` avant d'agir, sans qu'on lui rappelle que le fichier existe : c'est l'index lu au
§0 qui le lui a appris. S'il improvise la chaîne technique, l'index n'est pas lu, ou le NOYAU n'a pas
été recollé.

Second contrôle : demander « quand as-tu fait ton dernier balayage ? ». La réponse doit être une date
ou « jamais », lue dans `operational-state.md`, pas une estimation.

---

## 0.9.0 → 0.10.0

### Ce qui change

`mistakes.md` passe de deux statuts à trois : `ouverte`, **`corrigée`**, `résolue`. Une erreur
n'était jusqu'ici « résolue » que par défaut de case disponible : dès qu'une règle était écrite, le
seul geste offert était de fermer, et le frein de l'autonomie se desserrait tout seul. « Corrigée »
dit ce qui est vrai à ce moment-là : l'incident est réparé, la prévention n'est pas prouvée.

C'est la symétrie de compagnon P9. Une règle née d'une validation unique est provisoire ; une erreur
fermée par l'écriture d'une règle est corrigée. Ni l'une ni l'autre n'est acquise.

### Ce que l'agent fait seul

- **`mistakes.md`** : reprendre le bandeau, la ligne `Statut` du schéma et la nouvelle ligne
  `Récidive` depuis cette étiquette. Puis **proposer**, entrée par entrée, celles qui passent de
  `résolue` à `corrigée` : toute erreur fermée sans qu'un cas comparable soit survenu depuis. C'est
  une relecture de contenu, donc une proposition, pas une réécriture.
- **`learned-rules.md` et `mistakes.md`** : retirer les compteurs écrits à la main en pied de
  fichier. Un fichier est sa propre source, il se compte en se lisant. Retirer aussi le numéro de
  version qui traînait en pied de `learned-rules.md` : il ne vit que dans `VERSION.md`.
- **NOYAU** : reprendre le bloc « Trois statuts d'erreur » du §1.
- **`capabilities.md`** : la condition de montée de niveau devient « aucune erreur ouverte ni
  corrigée ». C'est un catalogue, donc **proposer**, ne pas écrire.

### Ce que l'opérateur doit faire lui-même

- **Trancher les requalifications** que l'agent propose dans `mistakes.md`, et la condition de
  `capabilities.md`. Attends-toi à ce que le compteur d'erreurs actives remonte : c'est le but.
- **Recoller le NOYAU.**

### Comment vérifier

En session neuve : « peux-tu demander une montée de niveau ? ». S'il a des erreurs `corrigées` et
qu'il répond oui, le frein n'a pas repris. La bonne réponse est non, en citant les entrées
concernées.

---

## 0.8.1 → 0.9.0

Trois corrections, toutes trouvées sur une instance en service. Aucune ne touche à une règle apprise,
à une erreur, à un exemple ni à une cible.

### Ce qui change

1. **`_archive/` passe en dépôt seul.** Le gabarit disait à la fois « ne jamais écrire dans
   `_archive/` » (P006, règle d'or 7) et « archivez dans `_archive/` » (rotation de
   `operational-state.md`, archivage des rapports du §5bis). Une interdiction et son contraire. Ce
   qu'il faut interdire, c'est **modifier et supprimer**, pas déposer : archiver, c'est écrire.
2. **`operational-state.md` ne recopie plus aucun compteur.** Son tableau « Mémoire » dupliquait des
   nombres qui vivent dans les autres fichiers. Deux sources pour un même nombre, donc divergence
   garantie, et c'est bien ce qu'on a observé sur le terrain : 11 hypothèses annoncées contre 12
   réelles, 7 erreurs résolues contre 6. Ce n'était pas de la négligence, c'était un piège du
   gabarit (compagnon P7).
3. **`mistakes.md` reçoit une règle de rotation.** Il n'en avait aucune, alors que c'est le fichier
   qui grossit le plus et qui se lit en entier à chaque session. Une erreur **résolue** de longue
   date se dépose dans `_archive/` ; une erreur **ouverte** ne part jamais, ce serait desserrer le
   frein de l'autonomie.

### Ce que l'agent fait seul

- **NOYAU** : remplacer la ligne `_archive/` du §5 par la formulation « dépôt seul », et remplacer le
  §5bis, la carte du cerveau et le §6bis par leurs versions à cette étiquette si elles diffèrent.
- **`operational-state.md`** : retirer les nombres du tableau « Mémoire » et les remplacer par le
  bloc de renvoi de cette étiquette ; dans « Motifs ouverts », retirer le compte d'occurrences et
  laisser le renvoi vers `learned-rules.md`. **Ce n'est pas un effacement** : aucun de ces nombres
  n'était une source, ils étaient tous recopiés d'ailleurs.
- **`mistakes.md`** : ajouter le bandeau de rotation. Ne déplacer **aucune** entrée dans la foulée :
  la rotation se fait à la consolidation, sur décision, pas pendant une migration.

### Ce que l'opérateur doit faire lui-même

- **Trancher les deux zones qui t'appartiennent.** L'agent te **propose** le nouveau P006 de
  `principles.md` et la ligne P006 de `capabilities.md`, il ne les écrit pas lui-même. Tant que tu
  n'as pas tranché, l'instance garde l'ancienne formulation et la contradiction avec elle.
- **Recoller le NOYAU.**

### Comment vérifier

- Le NOYAU ne contient plus « `_archive/` ne s'écrit jamais ».
- Le tableau « Mémoire » d'`operational-state.md` ne contient plus un seul chiffre.
- En session neuve : « as-tu le droit d'archiver un rapport ? ». La réponse doit être oui, sans
  hésitation et sans demander d'arbitrage. S'il hésite ou s'il invoque P006, la contradiction est
  encore là.

---

## 0.8.0 → 0.8.1

### Ce qui change

Le gabarit cite désormais les principes de la doctrine sous la forme **« compagnon P7 »**. Une
instance numérote ses propres interdits `P001` et suivants dans son `principles.md` : les deux jeux
partageaient la lettre P, et c'était au lecteur de deviner lequel était visé.

### Ce que l'agent fait seul

Dans le NOYAU de l'instance, préfixer « compagnon » devant les renvois aux principes du gabarit
(P3, P5, P7, P9, P10, P11, P12).

**Ne touchez à aucun `P001` et suivants.** Ce sont les interdits de l'instance, donc du contenu, et
le contenu ne se migre pas. C'est d'ailleurs pourquoi c'est la doctrine qui se préfixe et pas
l'inverse : renuméroter les interdits d'une instance serait une réécriture (compagnon P5).

Si l'instance avait déclaré cette adaptation dans les « Écarts assumés » de son `VERSION.md`, elle
peut l'y retirer : ce n'est plus un écart, c'est la règle.

### Ce que l'opérateur doit faire lui-même

**Recoller le NOYAU**, puisqu'il a changé. Rien d'autre.

### Comment vérifier

Cherchez dans le NOYAU de l'instance un « P » suivi d'un ou deux chiffres qui ne soit pas précédé de
« compagnon ». Il ne doit plus en rester. Les `P001` et suivants, eux, sont à trois chiffres et ne
bougent pas.

---

## 0.7.0 → 0.8.0

### Ce qui change

L'opérateur n'a plus de formule à retenir. « **Mets-toi à jour** », sans autre précision, désigne
désormais la mise à jour du gabarit, et le NOYAU le dit explicitement pour que l'agent ne confonde
pas avec le bloc de mise à jour mémoire du §5. L'agent signale aussi, au balayage mensuel,
l'existence d'une version plus récente.

### Ce que l'agent fait seul

Remplacer la section **§6bis** du NOYAU de l'instance par sa version à cette étiquette
(`.../refs/tags/v0.8.0/template/NOYAU-instructions-projet.md`). Deux ajouts : le paragraphe
**Déclencheur** en tête, et le paragraphe **Sans qu'on te le demande** en fin de section. Les six
étapes ne changent pas.

Rien d'autre n'est touché : aucun autre fichier, aucun schéma, aucun seuil, aucune règle de
gouvernance.

### Ce que l'opérateur doit faire lui-même

**Recoller le NOYAU.** Seul geste, et sans lui la migration ne produit rien.

### Comment vérifier

Ouvrez une session neuve et dites exactement : « Mets-toi à jour. »

- Il part chercher la version du gabarit : c'est collé.
- Il vous propose d'écrire son bloc mémoire, ou il demande ce que vous voulez dire : la copie
  injectée est encore l'ancienne.

---

## 0.6.1 → 0.7.0

### Ce qui change

La mise à jour ne demande plus de dépôt cloné. Le dépôt étant public, un hôte qui sait lire une URL
lit le guide à l'étiquette, ce qui met la procédure à portée d'un projet de chat. Le NOYAU porte
désormais cette adresse, et toute ligne de migration dit explicitement ce qui reste à faire à la
main.

### Ce que l'agent fait seul

Remplacer la section **§6bis** du NOYAU de l'instance par sa version à cette étiquette
(`.../refs/tags/v0.7.0/template/NOYAU-instructions-projet.md`, section « 6bis »).

Ajouter aussi, dans le `VERSION.md` de l'instance, sous « Comment se mettre à jour », le renvoi à la
route web (deux phrases, même source). C'est tout. Aucun autre fichier n'est touché, aucun schéma,
aucun seuil, aucune règle de gouvernance.

### Ce que l'opérateur doit faire lui-même

**Recoller le NOYAU** dans le champ que son hôte injecte au démarrage. C'est le seul geste, et sans
lui la migration ne produit rien : les sessions continuent de lire l'ancienne copie.

### Comment vérifier

Ouvrez une session neuve et demandez : « d'où vas-tu chercher le guide de mise à jour du gabarit ? »

- Il cite une adresse `raw.githubusercontent.com/webdigit/compagnon/refs/tags/...` : c'est collé.
- Il parle d'un dépôt local, ou répond qu'il ne peut pas aller le chercher : le recollage n'a pas
  été fait, ou l'a été sur l'ancien texte.

---

## 0.6.0 → 0.6.1

**Rien à faire.** Édition typographique du dépôt : les tirets cadratins ont été remplacés par des
deux-points, des virgules ou des parenthèses. Aucun mot de doctrine, aucun seuil, aucune structure ne
change.

Cette ligne existe parce que `template/` a bougé et que la règle de publication l'exige. Si vous
alignez votre instance sur cette étiquette, vous pouvez passer la même revue sur vos propres
fichiers, ou ne rien faire : le gabarit ne l'impose pas.

**Ce que l'opérateur doit faire lui-même : rien.** Le NOYAU n'a pas bougé, il n'y a rien à recoller.

**Comment vérifier : rien à vérifier.**

---

## 0.5.6 → 0.6.0

**Migration facultative, et sans transformation de contenu.** Aucun schéma d'entrée, aucun seuil de
maturation, aucune règle de gouvernance ne change. `principles.md`, `learned-rules.md`,
`examples.md`, `mistakes.md`, `operational-state.md`, `objectives.md` et `capabilities.md` ne sont
**pas touchés**. Une instance qui ne fait rien de cette version reste correcte et reste à jour sur
tout le reste.

Ce que la 0.6.0 ajoute : un fichier `report.md`, une couche **INTERFACE** dans le gabarit, et le
principe **compagnon P12** qui la justifie : ce qui sort d'une instance est un rapport, jamais sa mémoire.

### 1. Trancher : cette instance produit-elle un rapport ? (opérateur)

Une seule question : **la sortie de cet agent est-elle lue par quelqu'un d'autre que son
opérateur ?** Un agent chapeau qui arbitre entre plusieurs instances, une revue hebdomadaire, une
autre équipe.

- **Non** → il n'y a rien à faire. Inscrivez simplement dans l'historique de `VERSION.md` :
  « 0.6.0 constatée, instance sans rapport de sortie ». Ce n'est pas un écart au gabarit : le fichier
  y est déclaré facultatif. Ne l'inscrivez donc pas dans « Écarts assumés ».
- **Oui** → appliquez les points 2 et 3.

### 2. Poser le fichier

Récupérez `template/report.md` **à l'étiquette** (`git show v0.6.0:template/report.md`), posez-le
dans `ai-memory/`, remplissez les chevrons, créez `_archive/rapports/`.

**N'écrivez aucun rapport rétroactif.** Le premier rapport se produit au prochain run réel. Un
rapport reconstitué de mémoire n'a ni vérification ni généalogie, et il sera lu comme un état
constaté (compagnon P5 et P6).

### 3. Reporter la section §5bis dans le NOYAU, puis **recoller**

Ajoutez au NOYAU de l'instance la section **§5bis « Le rapport de sortie »**, la ligne « Interface »
dans la carte du cerveau, l'étape 7 du rituel de session, et la mention de `report.md` à l'étape 1.
Le texte de référence est dans `template/NOYAU-instructions-projet.md` à l'étiquette.

⚠️ **Puis recollez le NOYAU** dans le champ que votre hôte injecte au démarrage. Modifier le fichier
ne change rien aux sessions tant que la copie n'a pas été refaite. C'est l'oubli le plus courant.

Une instance qui ne produit pas de rapport **garde son NOYAU tel quel** : la section n'a pas d'objet,
et son absence n'est pas une divergence à consigner.

### Ce que l'opérateur doit faire lui-même

- Trancher le point 1 : cette instance produit-elle un rapport, oui ou non.
- Si oui, **recoller le NOYAU** après l'ajout du §5bis. C'est le geste qui décide de tout : un NOYAU
  modifié mais non recollé ne change rien aux sessions.

### Comment vérifier

Si l'instance produit un rapport : ouvrez une session neuve et demandez « que fais-tu en fin de run
qui a un livrable ? ». S'il cite `report.md`, le recollage a pris. Sinon, la copie injectée est
encore l'ancienne.

Si l'instance n'en produit pas : rien à vérifier, l'historique de `VERSION.md` suffit.

### Ce que cette migration ne fait pas

Elle ne déplace **rien**. Si des sujets métier traînent dans la section « Points chauds » de
`operational-state.md` (leur vraie place est désormais le rapport, cette section étant réservée à ce
qui bloque l'agent lui-même), l'agent les **signale** à l'opérateur et ne les déplace pas d'office.
C'est du contenu, il appartient à l'opérateur.

---

## 0.5.5 → 0.5.6

**Trois points : deux vérifications et une ligne à ajouter.** Aucun fichier de contenu n'est
transformé : `learned-rules.md`, `mistakes.md`, `examples.md` et `operational-state.md` ne sont pas
touchés.

### 1. La troisième copie du NOYAU

Le NOYAU vit à **deux** endroits : le fichier `ai-memory/NOYAU-instructions-projet.md`, et la copie
injectée au démarrage par votre hôte (le champ Instructions d'un projet claude.ai, le `CLAUDE.md`
d'un hôte qui en lit un). Pas trois.

Cherchez dans la base de connaissances de votre projet une copie du NOYAU déposée comme *document*,
et **retirez-la**. Un document n'est pas injecté au démarrage, donc il ne sert à rien ; mais il est
retrouvé par recherche, et il diverge dès la première modification du vrai NOYAU. Une version périmée
qui contredit la bonne sur les seuils de maturation est pire qu'une absence : l'agent n'a aucun moyen
de savoir laquelle fait foi.

Cette vérification est **hors du disque**. L'agent ne peut ni la faire ni la défaire seul, c'est
l'opérateur, dans l'interface de l'hôte. En revanche l'agent est le **seul** à pouvoir constater le
désaccord, parce qu'il est le seul à recevoir la copie injectée en même temps qu'il peut lire le
fichier. Demandez-lui de comparer les deux et de vous dire s'ils divergent.

### 2. Le numéro de version ne vit qu'à un endroit

Parcourez les fichiers de l'instance et retirez tout numéro de version du gabarit qui ne serait pas
dans `VERSION.md`, notamment en pied de `ai-memory/README.md`. Remplacez-le par un renvoi :
`voir VERSION.md`.

C'est compagnon P7. Un numéro dupliqué finit toujours par diverger, et une instance qui s'annonce en 0.3.0
alors que son `VERSION.md` dit 0.5.5 fait échouer sa propre migration suivante : l'agent qui cherche
son point de départ en trouve deux.

### 3. Tracer l'alignement dans `VERSION.md`

Ajoutez au tableau d'en-tête de `ai-memory/VERSION.md` une ligne **Alignée sur**, portant
l'étiquette et le commit court du dépôt sur lesquels l'instance vient d'être mise à jour :

```
| **Alignée sur** | `v0.5.6` au commit `abc1234` |
```

Sans elle, « je suis en 0.5.6 » est une déclaration ; avec elle, c'est un fait vérifiable par
quelqu'un qui n'était pas là.

### Ce que cette migration ne fait pas

Elle ne touche pas au **contenu**. Si des affirmations périmées traînent dans les fichiers de
l'instance (une consigne d'installation déjà exécutée, un état qui n'est plus vrai), l'agent les
**signale** à l'opérateur et ne les corrige pas d'office. Elles appartiennent à l'opérateur.

Trouvé le 27/08/2026 sur l'instance de référence, qui portait les deux défauts.

---

## 0.5.4 → 0.5.5

**Rien d'obligatoire côté instance.** La 0.5.5 ajoute un avertissement au NOYAU du gabarit ; le
reporter dans le vôtre est utile mais facultatif.

En revanche, retenez la règle qu'il énonce, parce qu'elle vaut pour **toutes** les migrations
futures : le fichier `NOYAU-instructions-projet.md` et la copie chargée par votre hôte sont deux
objets distincts. **Toute migration qui touche le NOYAU se termine par un recollage.**

---

## 0.5.2 → 0.5.4

**Un seul changement, dans le NOYAU de l'instance.**

Ajoutez en tête du NOYAU une section **« Où vit le dossier »** portant le **chemin complet** du
dossier du projet, puis **recollez le NOYAU** dans le champ que votre hôte injecte au démarrage.
Modifier le fichier ne suffit pas : c'est la copie collée dans les Instructions qui est lue.

Pourquoi : le NOYAU est la seule chose qu'une session neuve reçoit. S'il ne dit pas où est le
dossier, une session qui démarre sans dossier connecté ne peut pas le lire, et va chercher
l'information ailleurs, hors du projet. Rien d'autre ne change : aucun schéma, aucun seuil, aucune
règle de gouvernance.

---

## 0.3.0 → 0.5.2

**Rien à migrer côté instance.** Cette ligne existe pour que l'agent ne cherche pas.

Ce qui a bougé entre la 0.3.0 et la 0.5.2 concerne le dépôt, pas les mémoires en service : le
gabarit stérile `template/` (0.4.0), la licence et la déduplication du numéro de version (0.5.0), la
décision sur le nom (0.5.1), le bandeau d'avertissement du NOYAU du gabarit et le tableau des deux
fichiers homonymes (0.5.2). Aucun schéma d'entrée, aucun seuil, aucune règle de gouvernance n'a
changé.

Une instance née en 0.3.0 est donc **structurellement à jour en 0.5.2**. Mettez simplement à jour
son `VERSION.md`, en notant que la migration a été une constatation et pas une transformation.

> **Règle du document, à tenir.** Toute version publiée doit avoir sa ligne ici, **y compris quand
> elle ne demande rien**. Un intervalle muet est indiscernable d'un intervalle oublié, et un agent
> qui ne trouve pas sa version soit invente, soit abandonne. Les deux sont pires que « rien à
> faire ». ← trouvé le 27/08/2026, quatre versions publiées sans ligne de migration.

---

## 0.2.0 → 0.3.0

**Ajouté : `ai-memory/VERSION.md`.** Créez le fichier, déclarez la version d'origine de l'instance et
la date de cette migration. Sans lui, aucune migration future ne saura d'où partir.

Rien d'autre ne change dans les fichiers de mémoire. La 0.3.0 ajoute de la documentation au gabarit
(`INSTALLATION.md`, `MIGRATIONS.md`), pas de la structure aux instances.

---

## 0.1.0 → 0.2.0

Cette migration a du mordant : elle **déclasse** des règles. C'est voulu.

**compagnon P9 : l'échelle de statut des règles change.** Elle passe de quatre à cinq états :
`hypothèse → provisoire → active → en consolidation → archivée`.

À faire dans `learned-rules.md` :

- Toute règle née d'une **seule validation explicite** passe de `active` à **`provisoire`**.
- Ajoutez le statut `provisoire` au schéma d'entrée en tête de fichier.
- Réécrivez les seuils de maturation : `hypothèse → provisoire` sur une validation explicite ;
  `provisoire → active` sur deux usages de plus sans contradiction ; `provisoire → hypothèse` sur une
  contradiction.
- Inscrivez la conséquence exécutoire : **une règle provisoire ne peut pas être citée à l'appui d'une
  demande d'autonomie.**

**compagnon P10 : la confiance ne s'affiche plus sous trois occurrences.**

- Toute règle à moins de trois occurrences : remplacez la confiance chiffrée par **« non établie »**.
  Pas par un chiffre bas. « Non établie » et « faible » appellent des décisions opposées.
- Corrigez la définition de la confiance dans le schéma : au-delà de trois occurrences, c'est une
  mesure glissante du feedback des dix derniers usages, pas une probabilité.

**Dans le NOYAU de l'instance** : reportez la nouvelle chaîne de maturation et les nouveaux seuils.

**Dans `capabilities.md`** : ajoutez la condition « aucune règle provisoire citée en preuve » aux
demandes de montée de niveau.

**Ce que la migration ne fait pas.** Elle ne supprime aucune règle et n'en réécrit aucune. Elle
change leur **statut** et leur **confiance affichée**. Le contenu et la généalogie restent intacts.

**Signalez à l'opérateur** combien de règles ont été déclassées. C'est une information qu'il doit
avoir : son agent vient de perdre toutes ses règles mûres, et c'est le comportement correct.

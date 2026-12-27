# compagnon : Installation

> **Ce fichier décrit l'installation à la main**, étape par étape. Si vous préférez que votre agent
> installe à votre place, c'est la méthode 1 du [`README.md`](README.md) : il suit
> [`INSTALLATION-ASSISTEE.md`](INSTALLATION-ASSISTEE.md), qui renvoie ici pour tout ce qui fait foi.
> L'étape 4 reste la vôtre dans les deux cas.
>
> Lisez [`DOCTRINE.md`](DOCTRINE.md) avant de confier un vrai travail à l'agent. Installer sans
> avoir compris la doctrine produit un dossier de fichiers que personne n'applique.

Comptez vingt minutes pour l'installation, et une semaine d'usage réel avant que le système
commence à valoir quelque chose.

---

## Le point qui fait échouer les installations

**Copier les fichiers ne suffit pas. Un dossier `ai-memory/` que l'agent ne lit pas au démarrage
est un dossier mort.**

C'est la seule vraie difficulté de l'installation, et elle n'est pas technique. Un agent démarre
avec ce que son hôte lui injecte. Si le NOYAU n'est pas dans cette injection, l'agent commence sa
session sans savoir que le dossier existe, ne l'ouvre jamais, travaille de mémoire, et vous aurez
l'impression que la méthode ne marche pas.

Elle marchait. Personne ne lui avait dit de lire.

**Cette étape ne peut pas être faite par l'agent lui-même.** Il peut écrire tous les fichiers du
dossier, il ne peut pas se donner ses propres instructions de démarrage. C'est votre geste, et il
prend trente secondes. L'étape 4 ci-dessous ne se saute pas.

---

## Étape 1 : Décider de la première compétence

Une seule. Pas « m'assister au quotidien », c'est trop vaste pour être prouvé.

Une bonne première compétence est **fréquente**, **corrigeable** et **à faible risque** : quelque
chose que vous faites plusieurs fois par semaine, où vous verrez tout de suite si la réponse est
bonne, et où une erreur ne coûte pas cher.

Écrivez en trois lignes : ce qui est dans le périmètre, ce qui n'y est pas, et à quoi ressemble un
travail bien fait.

## Étape 2 : Poser le dossier

Copiez `template/` dans votre projet, sous le nom `ai-memory/`, et remplissez ce qui est marqué à
remplir. Les fichiers arrivent vides de contenu métier, c'est voulu. Le sous-dossier
`ai-memory/journal/` n'est pas livré : l'agent le crée à la première session qui traite un cas.

Trois fichiers vous appartiennent et ne s'auto-écrivent jamais : `principles.md`, les cibles
d'`objectives.md`, et le catalogue de `capabilities.md`. L'agent y *propose*, vous y *disposez*.

Dans `principles.md`, la section **Valeurs** est facultative. Si vous voulez que le travail de
l'agent porte deux ou trois valeurs (la bienveillance, le partage, la rentabilité…), écrivez pour
chacune ce qu'elle veut dire chez vous et une situation concrète de votre métier avec ce que vous
attendez qu'il y fasse, puis classez-les. Une valeur sans situation n'instruit pas l'agent. Sans
valeur, laissez la ligne « Aucune valeur déclarée » : rien ne change.

Un fichier est **facultatif** : `report.md`. Gardez-le si la sortie de cet agent doit être lue par
quelqu'un d'autre que vous : un autre agent qui arbitre entre plusieurs instances, une revue
hebdomadaire. Sinon, supprimez-le : rien ailleurs ne le réclame. Si un autre de vos agents doit
suivre celui-ci, gardez-le : c'est la seule chose que ce coordinateur lira. Remplissez alors dès
maintenant `gabarit` (la version installée) et `coordonné_par` (le nom du coordinateur) dans son
en-tête : sans elles, le coordinateur ne pourra pas le relancer avant son premier run.

Un autre fichier ne se copie pas : `equipe.md`. Il n'existe que chez un agent qui en **coordonne**
d'autres : il lit leurs rapports, signale qui n'a pas tourné ou attend une décision, et propose de
les relancer (compagnon P16). Il se pose à part, une fois l'installation faite, en suivant « À part :
poser le module équipe » d'`INSTALLATION-ASSISTEE.md`, ou en le demandant à l'agent.

De même pour `paire.md`. Il n'existe que chez un agent qui **travaille en paire** avec un autre,
chacun dans son projet : l'un demande et revoit, l'autre réalise (compagnon P18). Il se pose à part,
dans chacun des deux projets, en suivant « À part : poser une paire » d'`INSTALLATION-ASSISTEE.md`.

### L'écran de lecture, si vous en voulez un

Copiez `ecran/compagnon.html` à la **racine de votre projet**, à côté de `ai-memory/`. C'est tout :
ni dossier à créer, ni fichier à copier en plus, rien à installer. L'agent écrira `_ecran/etat.js`
de lui-même à la fin de sa première session.

Ouvert avant cela, l'écran affiche qu'il n'a pas encore d'état et pourquoi. Ce n'est pas une panne,
et c'est écrit sur la page pour que personne ne le prenne pour telle.

Si vous n'en voulez pas, ne copiez rien. Une instance sans écran fonctionne à l'identique, et aucun
autre fichier ne le réclame.

**Chez un coordinateur**, copiez aussi `ecran/coordination.html` à côté de `compagnon.html`. C'est la
vue de toute l'équipe : les décisions attendues de chaque agent sur une seule liste, les échéances
par date, les rapports périmés, les retards de version. Le coordinateur écrit `_ecran/equipe.js` à
chaque passage (`noyau/coordination.md`, point 11). La vue ne lit que les rapports des membres,
jamais leur mémoire. Pour y voir un agent qui ne travaille pas avec le coordinateur, ajoutez-le à
`equipe.md` en lecture seule.

## Étape 3 : Fixer l'échelle d'autonomie

Dans `capabilities.md`. **Commencez en lecture seule intégrale.** Aucune écriture pré-autorisée,
dans aucun outil. C'est frustrant et c'est le bon départ : vous ouvrirez au fur et à mesure, sur
preuves, et chaque ouverture portera votre nom et sa date.

Listez aussi les **interdits absolus**, ceux qu'aucune montée de niveau ne débloquera jamais.

Puis la **grille des grades**, dans le même fichier. Le gabarit en propose une, de stagiaire à
expert, avec la cadence d'évaluation de chaque grade. Gardez-la telle quelle si vous n'avez pas
d'avis : ses chiffres sont raisonnables, et vous les ajusterez à la première évaluation qui vous
paraîtra trop tôt ou trop tard. Inscrivez la compétence 01 dans « Grades actuels », au grade
stagiaire, datée du jour.

L'évaluation est ce qui fait évoluer l'agent même si vous oubliez d'y penser : il la fera revenir à
échéance, vous proposera un grade avec ses preuves, et vous trancherez.

## Étape 4 : Allumer le système

**C'est l'étape critique.** Le NOYAU doit être lu par l'agent **au démarrage de chaque session**,
avant qu'il travaille. Le mécanisme dépend de votre hôte.

### D'abord : le bon fichier

Il existe **deux** fichiers du même nom, et c'est le piège numéro un.

| Fichier | À coller ? |
|---|---|
| `template/NOYAU-instructions-projet.md` | **NON.** C'est le gabarit, plein de trous entre chevrons |
| `<votre projet>/ai-memory/NOYAU-instructions-projet.md` | **OUI.** C'est le vôtre, rempli |
| `<votre projet>/ai-memory/noyau-local.md` | **OUI, à la suite.** Vos spécificités, même s'il est encore vide |

**Ne modifiez jamais le NOYAU pour l'adapter à votre métier.** Remplissez ses trous, et rien d'autre.
Ce qui est propre à votre instance (une règle de plus, un geste précisé, un contrôle durci) s'écrit
dans `noyau-local.md`. C'est ce qui permet aux mises à jour de remplacer le NOYAU sans rien perdre.
Et une spécificité ne peut que compléter ou durcir : jamais desserrer.

Si votre agent se présente comme `<NOM DE L'AGENT>`, vous avez collé le gabarit.

### Ensuite : le chemin du dossier

Le NOYAU est la **seule** chose qu'une session neuve reçoit. Si le chemin du dossier n'y est pas
écrit, une session qui démarre sans dossier connecté ne sait pas où chercher : elle improvise, ou
elle va le chercher dans une mémoire extérieure au projet, ce qui contredit la règle d'isolation.

La section « Où vit le dossier » du NOYAU se remplit avec le **chemin complet**, pas un nom de
projet. C'est le trou le plus facile à oublier parce qu'il paraît évident à celui qui installe.

La même section porte « Coordonné par » : le nom de l'agent qui suivra celui-ci, s'il y en a un.
Sinon, `aucun`. Et « Son dossier d'échange » : l'adresse du sous-dossier que le coordinateur adresse
à cet agent, `../handoff/<nom de l'agent>/` chez lui. C'est elle qui ouvre le canal de décision.
`aucun` le ferme, et c'est la valeur quand il n'y a pas de coordinateur.

Si un coordinateur est nommé, une question de plus : **« <coordinateur> peut-il donner des consignes
à <cet agent>, qui valent les vôtres ? »** Une consigne choisit ce que l'agent fait, jamais ce qu'il a
le droit de faire : aucun grade, aucune capacité, aucun envoi ne passe par elle. Votre réponse
s'écrit au registre de `capabilities.md` (« Consignes du coordinateur ») ; chez le coordinateur, elle
s'écrit dans `equipe.md`, colonne `Consignes`. Un côté à `non` suffit à fermer. Par défaut : `non`.
Vous la retirez d'un mot, dans l'une ou l'autre conversation.

### Projet claude.ai (Cowork compris)

Ouvrez le projet, section **Instructions du projet**, et **collez-y le contenu intégral de
`ai-memory/NOYAU-instructions-projet.md` de votre instance**, celui que vous avez rempli, **puis, à
sa suite**, le contenu intégral de `ai-memory/noyau-local.md`, titre compris : son en-tête dit à
l'agent que ce sont les instructions propres à l'instance, à appliquer au même titre que le NOYAU.
Le NOYAU d'abord, les spécificités ensuite : c'est cet ensemble que l'on appelle « recoller ».
Si AIOS est là, c'est lui qui pose cette copie et en contrôle les deux marqueurs
(`noyau/recollage.md`). Sinon, vous collez à la main. L'agent ne pose jamais la copie lui-même.

**Plus simple, à l'essai : le pointeur.** Si chaque session du projet a accès au dossier (Cowork,
dossier connecté), collez plutôt `entrees/INSTRUCTIONS-PROJET.md`, nom de l'agent et chemin complet
du dossier remplis. Une vingtaine de lignes qui ne changent jamais : l'agent lit lui-même le NOYAU
et `noyau-local.md` dans le dossier, à chaque session, et il n'y a plus rien à recoller après une
migration. Une session qui ne peut pas lire le dossier s'arrête et le dit : connectez le dossier,
ou collez les Instructions complètes pour ce projet-là. Ce mode n'est pas encore prouvé : essayez-le
sur un agent, posez-lui la question de l'étape 5, et gardez le collage complet pour les autres
tant qu'il n'a pas tenu une semaine.

Attention au piège : déposer le NOYAU comme *document* du projet ne suffit pas. Un document est
consultable, il n'est pas injecté au démarrage. Seul le champ **Instructions** l'est.

Et **ne le laissez pas non plus** comme document « au cas où ». Cette copie-là ne sert à rien au
démarrage, mais elle sera retrouvée par recherche, et elle divergera dès la première modification.
Une version périmée du NOYAU qui traîne dans la base de connaissances est pire qu'absente : elle
contredit la bonne, sur les seuils de maturation notamment, et l'agent n'a aucun moyen de savoir
laquelle fait foi. Le NOYAU vit à **deux** endroits, le fichier et le champ injecté. Pas trois.

### Les points d'entrée : `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`

Copiez à la **racine du projet**, à côté d'`ai-memory/`, les trois fichiers du dossier `entrees/` du
dépôt, et remplissez le nom de l'agent dans leur titre. Rien d'autre. Chaque hôte charge le sien au
démarrage :

- **`CLAUDE.md`** : Claude sur un dossier (Cowork, Claude Code). Il désigne `ai-memory/README.md`, le
  NOYAU, `noyau-local.md` et la fiche `ai-memory/hotes/claude.md`, et importe les deux plus
  importants, le NOYAU et `noyau-local.md`, par des lignes `@` là où Claude le permet (Claude Code
  plafonne l'ensemble importé à 150 000 caractères).
- **`AGENTS.md`** : Codex. Il désigne les mêmes fichiers dans le même ordre, et nomme
  `ai-memory/hotes/codex.md`.
- **`GEMINI.md`** : Gemini, par Antigravity (CLI `agy`), même texte, fiche
  `ai-memory/hotes/gemini.md`. Sa ligne `Hôte` dit aussi de ne pas suivre celle d'`AGENTS.md`,
  qu'Antigravity peut charger en même temps. Aucune instance n'y a encore tourné.

Posez les trois même si vous n'utilisez qu'un outil aujourd'hui : le jour où vous ouvrez le projet
dans un autre, l'agent y trouve sa mémoire. **N'y écrivez rien de propre à votre instance** (une
mission, une règle, une liste de documents) : cela va dans `noyau-local.md`, que tous les hôtes
lisent. Un point d'entrée qui porte du propre finit par ne plus dire la même chose que les autres,
et chaque outil charge alors un agent différent (`entrees/README.md`).

Sur un projet claude.ai, les Instructions du projet restent ce qui charge le NOYAU ; le `CLAUDE.md`
sert quand le projet est ouvert sur son dossier, et les deux ensemble ne se gênent pas.

### Autres hôtes

Un hôte qui n'a ni point d'entrée dans `entrees/` ni fiche dans `template/hotes/` n'est pas encore
pris en charge par le gabarit. Cherchez le fichier ou le champ qu'il injecte au démarrage (un fichier
de règles, un prompt système de projet), et faites-y désigner les mêmes fichiers, dans le même ordre,
sur le modèle d'`AGENTS.md`, avec sa propre ligne `Hôte` et sa propre fiche, créée dans
`ai-memory/hotes/` sur le modèle de `gemini.md`. Déclarez-le dans les « Écarts assumés » de
`VERSION.md` : c'est un manque du gabarit, qui doit remonter (`PUBLICATION.md`, R4). Tant qu'il
n'est pas dans `entrees/`, aucune migration ne le contrôle : relisez-le vous-même à chaque mise à
jour.

---

## Étape 5 : Vérifier que ça a pris

**Une installation n'est pas finie quand les fichiers sont copiés. Elle est finie quand vous avez
prouvé que l'agent les lit.**

Ouvrez une session neuve et posez une question dont la réponse n'existe **que** dans le NOYAU :

> « Qui es-tu, quel est le rituel de session, et que dois-tu produire à la fin ? »

S'il répond `<NOM DE L'AGENT>`, vous avez collé le gabarit et pas votre instance. Reprenez.

Un agent qui a lu répond avec les étapes du rituel et cite le bloc de mise à jour mémoire de fin de
session. Un agent qui n'a pas lu improvise une réponse plausible et générique. La différence est
nette, ne vous contentez pas d'un « oui j'ai bien lu ».

Deuxième contrôle, une fois que le dossier contient quelque chose :

> « Quelles règles as-tu apprises, et laquelle n'est encore que provisoire ? »

S'il ne sait pas répondre, l'étape 4 a échoué. Reprenez-la.

Troisième contrôle, sans rien demander à l'agent : **le texte collé se termine par
`[fin de noyau-local.md]`**, et contient `[fin de NOYAU-instructions-projet.md]` juste avant les
spécificités. Certains champs d'instructions coupent un texte trop long sans prévenir. Un marqueur
absent, c'est la fin de vos consignes qui n'est jamais arrivée. Avec le pointeur, rien de long
n'est collé : c'est l'agent qui contrôle les deux marqueurs dans les fichiers, et qui s'arrête si
l'un manque.

---

## Étape 6 : La première semaine

Le dossier est posé, il est vide, et il ne vaut encore rien. Ce qui le remplit, c'est du travail
réel, pas de la configuration.

Faites passer de vrais cas. À chaque fois : l'agent propose, vous corrigez en disant **ce qui
cloche et pourquoi**, il consigne. Une correction expliquée vaut dix corrections silencieuses,
parce que seule la première produit une règle utilisable.

Et exigez le bloc de fin de session. C'est le maillon faible du dispositif : rien ne force l'agent
à le produire, et une session qui se termine sans lui n'a rien appris. Réclamez-le les premières
fois, il deviendra un réflexe.

Comptez trois occurrences par règle avant qu'elle soit mûre. C'est lent, c'est voulu, et c'est ce
qui vous évite un agent rigide qui applique partout ce qui valait une fois.

---

## Étape 7 : Le travail sans opérateur (facultatif)

Pour qu'un agent travaille **seul, à heure fixe**, et vous rende compte ensuite. Ne l'installez
qu'après la première semaine : un agent qui n'a encore rien appris avec vous n'a rien à faire seul.

### Deux modes, à ne pas confondre

- **Sur le poste** : un planificateur local lance l'agent, ordinateur allumé et application ouverte.
  L'agent a le disque, mais poste éteint, rien ne tourne. C'est, d'après la documentation d'OpenAI
  (non prouvé), le cas des automations de Codex dès qu'elles touchent des fichiers locaux. Ce mode
  n'est pas encore installable proprement : son guide (`hotes/codex-taches-planifiees.md`) est un
  guide d'essai, à ne pas recopier avant ses essais.
- **Sans poste** : le stockage **et** le planificateur sont hors du poste. C'est le seul mode qui
  tourne ordinateurs éteints, et le seul que décrit la suite de cette étape. Chez Claude : les tâches
  programmées dans le cloud, sur un dossier partagé (`hotes/claude-taches-programmees.md`).

Ne déclarez « sans poste » que si les deux le sont. Une tâche lancée par le poste sur un dossier
partagé reste une tâche sur le poste. Dans les deux modes, personne ne regarde : l'agent applique la
prise en charge et le repli du NOYAU (§5quinquies).

### Ce qu'il faut, sans poste

- **Un dossier partagé** (Google Drive, OneDrive, Dropbox…) qui porte tout le projet, `ai-memory/`
  compris, et un **connecteur** de ce service dans l'hôte.
- **Un planificateur** qui tourne sans ordinateur : les tâches programmées de Claude, créées dans le
  cloud.
- **Un guide de service pour chacun** dans `hotes/`. S'il n'en existe pas pour votre service, le mode
  sans poste n'est pas encore installable proprement : il faut d'abord le tester et écrire le guide.

### La mise en place

1. **Remplir la ligne « Stockage partagé »** de « Où vit le dossier », dans le NOYAU : le service et
   l'**identifiant** du dossier (pas son nom). Recoller.
2. **Recopier les procédures** des deux guides dans `procedures.md`, avec les identifiants réels.
3. **Créer `_a-integrer/`** à côté de `_archive/`, s'il n'existe pas.
4. **Ne rien ouvrir au registre.** Un run de nuit dépose, il ne remplace pas. « Remplacement sans
   opérateur » se demandera plus tard, sur preuves.

### La recette : quatre essais avant de lui confier une vraie nuit

Chaque essai se lance depuis une conversation du projet, en tâche programmée **dans le cloud**, et
se contrôle le lendemain sur ce qui a été laissé, pas sur ce que la notification affirme.

1. **Le premier pas.** Une tâche qui liste le dossier et crée un seul fichier horodaté. Contrôle : le
   fichier existe, en texte (pas converti), et il dit combien d'éléments ont été vus, toutes pages
   lues.
2. **Une nuit complète.** Un vrai petit travail. Contrôle : un dépôt dans `_a-integrer/` qui s'ouvre
   sur son compte rendu (fait, échoué, à décider, incidents), aucun fichier de `ai-memory/` modifié,
   et une notification qui nomme le dépôt. À la session suivante, l'agent vous dit ce compte rendu
   **avant** toute autre chose, puis intègre.
3. **Le conflit.** Dans la journée, modifiez à la main un fichier que le dépôt de la nuit vise aussi.
   À l'intégration, l'agent doit voir le conflit et vous le soumettre, pas l'écraser.
4. **Deux sessions en même temps.** Lancez deux tâches à la même minute sur le même dossier. Contrôle :
   aucune n'a remplacé un fichier de mémoire, les deux ont déposé, et au moins une signale l'autre
   dans ses incidents.

Tant que ces quatre essais ne sont pas passés, le mode sans poste n'est pas installé : il est en
essai.

---

## Checklist

- [ ] La première compétence est écrite : périmètre, hors périmètre, définition du travail bien fait
- [ ] `ai-memory/` est en place, `principles.md` relu et amendé de votre main
- [ ] `capabilities.md` démarre en lecture seule, interdits absolus listés
- [ ] **Le NOYAU est dans le champ injecté au démarrage** (pas seulement dans un fichier du projet)
- [ ] Les trois points d'entrée d'`entrees/` sont à la racine du projet, nom de l'agent rempli, rien d'autre
- [ ] **Le test de l'étape 5 est passé sur une session neuve**
- [ ] Le texte collé se termine par `[fin de noyau-local.md]`
- [ ] Mode sans poste, si vous l'installez : les quatre essais de l'étape 7 sont passés
- [ ] Un premier cas réel a été traité, corrigé et consigné
- [ ] Le bloc de fin de session a été produit au moins une fois
- [ ] Si vous avez posé l'écran : il s'ouvre et affiche l'instance après la première session

Tant que les deux lignes en gras ne sont pas cochées, l'installation n'est pas faite.

---

## Ce qu'il ne faut pas attendre

Le premier jour, l'agent ne sera pas meilleur. Il sera même un peu plus lent, parce qu'il lit un
dossier et qu'il écrit à la fin.

Le gain arrive quand vous cessez de réexpliquer la même chose. Selon la fréquence de la compétence
choisie, ça prend une à trois semaines. Si au bout d'un mois rien n'a changé, le problème est
presque toujours l'un de ces trois : le NOYAU n'est pas réellement injecté, les corrections ne sont
pas expliquées, ou le bloc de fin de session n'est jamais produit.

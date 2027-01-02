# compagnon

**Français** · [English](README.md)

**Une méthode pour qu'un agent apprenne de vous, et gagne son autonomie par preuves.**

Pas un logiciel. Pas une dépendance. Un dossier de fichiers texte et une doctrine qui les fait
vivre.

## À quoi ça ressemble

L'agent tient sa mémoire en fichiers texte. Si vous préférez la lire d'un coup d'œil, un **écran**
facultatif l'affiche, sans rien installer : un double-clic sur une page. En tête, ce qui attend
votre décision ; ensuite, les erreurs qui freinent ses montées de niveau et les règles qu'il
apprend.

![L'écran d'une instance : ce qui attend votre décision, le frein, les erreurs et les règles à confirmer](images/ecran-instance.png)

Avec plusieurs agents, la **vue de coordination** met toute l'équipe sur une page : les décisions
attendues de chacun, avec la recommandation de l'agent, puis les échéances.

![La vue de coordination : les décisions attendues de toute l'équipe et les échéances](images/vue-coordination.png)

_Captures faites sur les exemples fictifs livrés dans [`ecran/`](ecran/) : aucune donnée réelle._

Pour suivre plusieurs agents depuis votre poste, l'application facultative
[**Compagnon AIOS**](https://github.com/webdigit/compagnon-AIOS) les montre sur un **Plateau** : au
travail à leur bureau, au repos au salon, en salle d'attente quand ils attendent votre décision, à
l'infirmerie quand le Docteur a relevé un problème. Vous y accordez une recommandation d'un clic.

![Le Plateau de Compagnon AIOS : les agents à leur poste, au salon ou en attente de votre décision](images/aios-plateau.png)

_Agents fictifs._

---

## Installer

Deux méthodes. La première ne demande ni git ni manipulation de fichiers : c'est votre agent qui
installe. Il lui faut pour cela le droit d'écrire dans un dossier de votre ordinateur : le mode
**Cowork** de l'application Claude de bureau, Claude Code, ou l'application **Codex** de bureau. Une
conversation sur claude.ai, dans le navigateur, ne le peut pas : prenez alors la méthode 2.

### Méthode 1 : laisser l'IA installer (recommandée)

1. **Créez un dossier vide** sur votre ordinateur, par exemple `Documents/mon-agent`.
2. **Ouvrez ce dossier comme projet.** Dans l'application Claude de bureau, en mode Cowork : créez
   un projet et choisissez ce dossier. Dans Codex : ouvrez ce dossier comme projet.
3. **Ouvrez une conversation** dans ce projet et collez-y cette consigne :

   ```
   Installe compagnon dans ce dossier.
   Suis pas à pas la procédure de ce fichier, sans sauter d'étape :
   https://raw.githubusercontent.com/webdigit/compagnon/main/INSTALLATION-ASSISTEE.md
   Si tu ne peux pas lire cette adresse, dis-le-moi : je téléchargerai le dépôt dans ce dossier.
   ```

4. **Répondez à ses questions**, une à la fois : qui vous êtes, ce que l'agent doit apprendre en
   premier, ce qu'il ne doit jamais faire. Il écrit le dossier `ai-memory/` à partir de vos réponses,
   et pose à la racine le fichier que chaque outil lit au démarrage (`CLAUDE.md`, `AGENTS.md`,
   `GEMINI.md`). Il récupère le gabarit à part : votre dossier ne devient jamais une copie du dépôt.
5. **Faites l'étape qu'il ne peut pas faire à votre place.** Dans Claude, il vous demande de coller
   un texte dans les **Instructions du projet**. C'est ce qui fait que l'agent relit sa mémoire à
   chaque nouvelle conversation, et que ses tâches programmées la reçoivent aussi. Sans ce geste, le
   dossier existe mais personne ne le lit. Dans Codex, il n'y a rien à coller : `AGENTS.md` suffit,
   vous vérifiez seulement qu'il est bien à la racine.
6. **Arrêtez là la conversation d'installation.** Elle a posé l'agent, elle n'est pas l'agent : ce
   que vous voulez lui faire faire ensuite se demande dans ses conversations à lui.
7. **Vérifiez**, dans une **nouvelle** conversation du même projet : « Qui es-tu, quel est le rituel
   de session, et que dois-tu produire à la fin ? ». L'agent doit répondre sous le nom choisi et
   décrire son rituel. S'il reste vague, l'étape 5 n'a pas pris.

### Méthode 2 : à la main

1. **Téléchargez le dépôt** : bouton vert **Code** en haut de cette page, puis **Download ZIP**, et
   décompressez-le.
2. **Copiez `template/`** dans le dossier de votre projet, sous le nom `ai-memory/`, et remplissez ce
   qui est marqué à remplir.
3. **Copiez les trois fichiers d'`entrees/`** (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) à la racine du
   projet, nom de l'agent rempli. Sur un projet Claude, **collez aussi le NOYAU rempli**, puis
   `noyau-local.md` à sa suite, dans les Instructions du projet ; ou, à l'essai, le pointeur
   `entrees/INSTRUCTIONS-PROJET.md`, qui n'aura jamais à être recollé. Sous Codex, `AGENTS.md`
   suffit.
4. **Vérifiez** avec la même question, dans une conversation neuve.

Le détail de chaque étape, les autres outils et les pièges connus sont dans
[`INSTALLATION.md`](INSTALLATION.md). Comptez vingt minutes pour installer, et une semaine d'usage
réel avant que le système commence à valoir quelque chose.

---

## Bien s'en servir

- **Clôturez chaque conversation.** Avant de la quitter, dites « clôture ». L'agent produit son bloc
  `MISE À JOUR MÉMOIRE` : ce qu'il a appris, ce qu'il a écrit, ce qui attend votre décision. Une
  conversation fermée sans ce bloc n'a rien appris. Relisez-le : c'est là que la complaisance se
  voit.
- **Une simple question ne coûte pas une séance de travail.** Si vous voulez seulement parler de sa
  mémoire, de son fonctionnement ou du projet, sans cas à traiter ni action à faire, l'agent lit le
  strict nécessaire et clôt d'une ligne. Dès qu'il faut agir, ou dans le doute, il reprend son
  rituel complet.
- **Clôturez avant que la conversation déborde.** Quand une conversation s'allonge, l'outil résume
  les anciens échanges pour faire de la place, et ce qui n'a pas été écrit se perd. Clôturez, puis
  ouvrez une conversation neuve dans le même projet.
- **Pour reprendre, ouvrez une nouvelle conversation, pas l'ancienne.** Inutile de recoller
  l'historique : l'agent relit sa mémoire à l'ouverture et repart de ce qui est écrit, pas de ce qui
  a été dit. Un travail resté en plan, redites-le-lui en une phrase.
- **Un sujet par conversation.** Deux sujets mêlés donnent un bloc de fin confus et des règles mal
  rangées.
- **Corrigez en disant pourquoi.** « Non » ne produit rien. « Non, parce que… » produit une règle.
- **Tranchez ce qui attend.** L'agent rappelle les décisions en attente à chaque ouverture. Chacune
  arrive instruite : une question fermée, vérifiée à la source, avec ses options et une ligne
  **Recommandation**. Vous choisissez, vous n'écrivez pas de paragraphe : en séance, il en présente
  cinq au plus et vous répondez par codes (« 1A, 2 ok, 3 abandon »). Tant que vous ne répondez pas,
  rien ne monte, mais rien n'est refusé non plus.
- **Les décisions toujours accordées sont déléguées.** Certaines reviennent sans cesse dans les
  mêmes termes, comme ouvrir l'écriture de nuit quand l'agent a fait ses preuves, ou trier un
  fichier devenu trop lourd. Elles sont actives par défaut, dans « Délégations » de
  `capabilities.md` : l'agent le fait seul au démarrage et vous le dit à l'ouverture. La
  maintenance de base (intégrer ses dépôts, archiver ce qui dépasse, ranger les doublons de
  synchronisation) se fait ainsi sans vous, même la nuit ; rien ne se supprime, tout s'archive.
  Les choix courants, internes, réversibles et déjà recommandés, se règlent de la même façon et
  s'inscrivent dans `choix-courants.md` avec de quoi revenir en arrière : un mot de vous les défait.
  Clients, argent, envois, sites en ligne, suppressions, droits et grades restent toujours à vous.
  Écrivez `retirée` sur une ligne pour reprendre la main. Avec une équipe, vous pouvez aussi
  laisser le pilote trancher ce qui reste de la maintenance de chaque agent, et le mettre à jour
  du gabarit : un clic dans AIOS. Une migration archive d'abord ce qu'elle remplace et se défait.
- **Donnez une date de verdict à un essai.** Une nouvelle façon de faire, une mission confiée à deux
  agents : dites dès le départ quand et sur quel critère vous jugerez. À la date, une seule
  décision : continuer, ajuster ou abandonner.
- **Parlez à votre agent dans ses conversations à lui.** Une demande qui lui arrive d'une autre
  conversation (celle qui l'a installé, par exemple), même si elle dit que vous êtes d'accord, ne
  vaut pas accord pour lui : il la prépare et vous demande de confirmer. C'est voulu, ne le
  contournez pas en faisant agir l'autre conversation à sa place.
- **Un même agent, plusieurs outils.** Le même dossier s'ouvre sous Claude ou sous Codex : chacun
  lit son point d'entrée et la fiche de ce qu'il sait faire, et l'agent suit les mêmes règles dans
  les deux. Évitez seulement deux conversations qui travaillent en même temps sur le même
  dossier.
- **Pour mettre à jour, dites « Mets-toi à jour. »** dans une conversation neuve. L'agent rattrape la
  dernière version publiée et vous dit ce qui reste à faire de votre côté.

---

## Aller plus loin

Des modules facultatifs, à poser une fois que l'agent a fait ses preuves avec vous. Aucun ne lui
donne d'autonomie : il travaille dans ce que vous lui avez déjà accordé.

### Faire travailler l'agent sans vous : les tâches planifiées

Une **tâche planifiée** lance l'agent à heure fixe : un tri chaque matin, une veille la nuit, un
relevé chaque lundi. Il lit sa mémoire comme dans n'importe quelle conversation, fait sa tâche, et
vous laisse ce qu'il a fait : son rapport, et un **dépôt** pour ce qu'il n'a pas le droit d'écrire
seul dans sa mémoire. À votre retour, il ouvre la conversation sur ce compte rendu : ce qui a été
fait, ce qui a échoué, ce qui attend votre décision. Puis il intègre avec vous.

- **Personne ne regarde, donc il en fait moins**, pas plus : un run sans vous ne lui rapporte aucun
  point, il dépose au lieu de réécrire sa mémoire tant que vous ne lui avez pas ouvert ce droit, et
  au moindre doute il se replie sur le dépôt.
- **Deux modes, à ne pas confondre.** Sans poste : ordinateur éteint, avec les tâches programmées de
  Claude dans le cloud et un dossier partagé (Google Drive). Sur le poste : ordinateur allumé et
  application ouverte, avec les automations de Codex, encore à l'essai.
- **Créez la tâche depuis une conversation de l'agent lui-même**, jamais depuis une autre : c'est là
  qu'elle tournera, avec sa mémoire.
- **Mise en place** : [`INSTALLATION.md`](INSTALLATION.md), étape 7, après une première semaine, avec
  quatre essais avant de lui confier une vraie nuit.

### Une équipe d'agents et son coordinateur

Si vous avez plusieurs agents, un par métier (le tri des emails, le planning, le support), l'un
d'eux peut **coordonner** les autres, ses **membres**. À chaque passage, il lit le rapport de chacun,
et rien d'autre, et vous fait un topo : qui n'a pas tourné, qui est périmé, qui attend votre
décision, ce qui presse.

- **Il ne lit jamais leur mémoire, et n'y écrit jamais.** Chaque membre reste maître chez lui, et ne
  publie que son rapport.
- **Relancer un membre se gagne.** Un membre n'a pas tourné : au début, le coordinateur vous propose
  de le relancer. Puis, membre par membre et grade après grade, vous pouvez lui ouvrir le droit de le
  relancer seul et de faire une tâche de test, puis de suspendre et réactiver sa tâche, puis d'en
  modifier le texte. Jamais de la supprimer, et jamais de retoucher ses propres consignes.
- **Une relance est la seule consigne d'un autre agent qu'un membre accepte**, et seulement de son
  coordinateur. Elle peut lui faire refaire sa tâche, ou s'y concentrer ; elle ne peut ni l'étendre,
  ni lui ouvrir quoi que ce soit.
- **Vos décisions passent par lui, si vous le voulez.** Plutôt que de passer de conversation en
  conversation, vous ouvrez un **canal de décision** : les questions de chaque membre montent chez le
  coordinateur, vous tranchez une fois dans sa conversation, il recopie votre décision mot pour mot
  au membre, qui l'applique. Il transmet, il ne décide pas.
- **Lui confier une consigne se délègue**, membre par membre et des deux côtés : sa consigne vaut
  alors la vôtre sur le travail du membre (quoi faire, quand), jamais sur ce qu'il a le droit de
  faire. Les questions qu'elle soulève remontent au coordinateur, et à lui seul. Vous la retirez
  d'un mot.
- **Une vue de toute l'équipe.** La vue de coordination met sur une page les décisions attendues de
  chaque agent, les échéances, les demandes d'autonomie, et une ligne par agent. Une case « ok »
  prépare la phrase à coller dans la conversation du coordinateur : elle ne décide rien à votre place.
  Un agent peut aussi entrer dans l'équipe **en lecture seule**, pour être vu sans être relancé.
- **Un seul niveau** : un coordinateur ne coordonne pas d'autres coordinateurs.
- **Ça a tourné** : le 04/10/2026, un coordinateur a relancé seul un membre en retard, ordinateur
  éteint, et le membre a rendu son rapport en indiquant qui l'avait relancé.
- **Mise en place** : demandez à l'agent choisi de « poser le module équipe de compagnon »
  ([`INSTALLATION-ASSISTEE.md`](INSTALLATION-ASSISTEE.md), « À part : poser le module équipe »).
  Chaque membre doit ensuite apprendre qui le coordonne : l'agent vous donne une phrase à coller
  dans une conversation de chaque membre.

### Deux agents sur un même travail : la paire

Deux agents peuvent travailler ensemble, l'un **pilote**, l'autre **exécute** : un agent de code et
son relecteur, un agent qui prépare et un autre qui envoie. Il faut deux projets distincts, chacun
avec sa mémoire, et que chacun puisse lire le dossier de l'autre (même stockage partagé, par
exemple).

- **Chacun écrit chez soi et lit chez l'autre.** Chaque agent publie dans son propre **dossier
  d'échange**, un sous-dossier par collègue, et ne lit chez l'autre que ce qui lui est adressé. Jamais
  sa mémoire, jamais le reste de son projet.
- **Une mission dit la preuve qu'elle attend.** Le pilote la demande, l'exécutant la rend, le pilote
  la revoit. Cette revue est l'avis d'un pair, pas le vôtre : elle n'accorde rien.
- **Un frein** : trois refus de suite arrêtent la mission et la portent à vous. Une mission close se
  range, rien ne s'efface. Si le pilote trouve une erreur de fond chez l'exécutant, il ouvre une
  mission de correction : c'est l'exécutant qui corrige chez lui.
- **La cadence se règle** : une tâche planifiée légère peut relever les échanges entre deux passages,
  sans relire toute la mémoire.
- **Mise en place** : dans une conversation de chacun des deux agents, demandez de « poser une paire
  compagnon » ([`INSTALLATION-ASSISTEE.md`](INSTALLATION-ASSISTEE.md), « À part : poser une paire »).

### Superviser tous vos agents : Compagnon AIOS

[Compagnon AIOS](https://github.com/webdigit/compagnon-AIOS) est une application gratuite qui lit
les dossiers de vos agents sur votre poste et vous montre, au même endroit, ce qui attend votre
décision. Elle ne fait rien raisonner elle-même et n'écrit pas dans la mémoire de vos agents : quand
vous acceptez une recommandation, elle pose un reçu daté et transmet votre accord dans le terminal
de l'agent.

- **Le Plateau** : un bureau vu de haut où chaque agent a sa place selon ce qu'il fait. Un clic
  ouvre son volet : la décision attendue, la recommandation, le bouton pour l'accepter.
- **Le Docteur** : un bilan de santé de chaque instance (fichier absent ou trop lourd, dépôts en
  attente d'intégration, doublon de synchronisation, décision sans recommandation), avec ce qu'il
  faut faire et un bouton pour demander sa recommandation à l'agent.
- **Le pilote** : d'un clic, vous laissez le coordinateur de l'équipe trancher la maintenance de
  ses membres et les mettre à jour du gabarit, ou vous ouvrez le canal de décision. AIOS lance
  aussi la tournée du pilote une fois par jour, à l'ouverture.
- **Installer** : depuis l'application Claude pour ordinateur (Windows ou macOS), chacun publie sa
  propre copie et l'installe comme une app. AIOS peut aussi installer Claude CLI s'il manque. Mode
  d'emploi dans le dépôt [compagnon-AIOS](https://github.com/webdigit/compagnon-AIOS).

AIOS est facultatif : une instance fonctionne à l'identique sans lui.

### Confier un morceau de travail : les sous-agents

Sur un outil qui en offre, l'agent peut confier de lui-même un morceau de sa tâche à un
**sous-agent**, souvent sur un modèle moins coûteux : ventiler des centaines de messages, chercher
dans des sources publiques, préparer un premier jet ou un comparatif, relire un texte à froid.

- **Seulement si c'est utile** : le morceau est délimité, se fait sans la mémoire de l'agent, et
  coûte plus à faire qu'à vérifier. Sinon, l'agent le fait lui-même.
- **Jamais une écriture, jamais un envoi, jamais une décision, jamais sa mémoire.** Le sous-agent
  rend un texte. L'agent le vérifie, le reprend et en répond comme de son propre travail.
- **Rien à installer** : la fiche de chaque outil dit s'il en offre et lesquels. Ce n'est pas une
  autonomie : aucun grade, aucune ligne au registre. Vous la fermez d'un mot si vous n'en voulez
  pas, ou la limitez à la lecture.

---

## Le problème

Votre agent est compétent et amnésique. Vous le corrigez, il comprend, et à la session suivante il
recommence. Le travail que vous investissez dans la correction ne s'accumule nulle part.

Les mémoires existantes retiennent des **faits** : votre prénom, votre pile technique, vos
préférences. Ce qu'il vous faut, ce sont des **jugements** : quoi vérifier avant d'affirmer, quel
délai est tenable, ce qu'il ne faut jamais promettre à un client.

Et il manque une seconde chose : rien ne borne ce que l'agent a le droit de faire. Il a vos accès,
donc il peut écrire, envoyer, supprimer. La seule chose qui l'en empêche est votre vigilance, à
chaque fois.

## Ce que fait compagnon

Il donne à l'agent un **cerveau de décision** relu à chaque session, et une **échelle d'autonomie**
qui ne monte que sur décision datée de votre part.

Concrètement, après quelques semaines d'usage réel :

- un playbook de règles apprises, chacune avec son origine, son score et sa maturité ;
- un journal d'erreurs qui nomme les causes racines, range chaque erreur dans une famille
  (conception, vérification, désalignement) pour voir ce qui se répète, et qui **bloque** les montées
  de niveau tant qu'une erreur reste ouverte ;
- des cas concrets réutilisables par analogie ;
- un tableau de bord de l'état courant, où chaque point à trancher porte la recommandation de
  l'agent ;
- un catalogue de capacités où chaque ouverture porte votre nom et sa date ;
- des **évaluations périodiques**, compétence par compétence, de stagiaire à expert : l'agent les
  fait revenir à échéance et prépare son dossier, vous accordez le grade. Le point se fait même si
  vous n'y pensez pas ;
- des **modes opératoires** pour les chaînes techniques que personne d'autre ne documente, avec leur
  niveau d'autonomie et leur date de péremption ;
- et, si vous en avez l'usage, un **rapport de sortie** : le seul fichier lisible de l'extérieur,
  par vous en trente secondes ou par un agent qui coordonne plusieurs de vos instances ;
- un **travail sans vous**, facultatif : à heure fixe, l'agent fait sa tâche, dépose ce qu'il n'a pas
  le droit d'écrire seul, et vous rend compte à votre retour (voir « Aller plus loin ») ;
- si vous avez plusieurs agents, un **module équipe** facultatif : l'un d'eux lit les rapports des
  autres, vous signale qui n'a pas tourné ou attend votre décision, et propose de les relancer. Il
  ne lit jamais leur mémoire, et relancer seul est une autonomie qu'il gagne, agent par agent. Vous
  pouvez aussi faire passer toutes vos décisions par lui, et tout voir sur une page (voir « Aller
  plus loin ») ;
- une **paire** facultative, pour deux agents qui travaillent ensemble : chacun écrit chez soi,
  l'autre vient lire (voir « Aller plus loin »).

**Il n'appartient à aucun outil.** La mémoire est la même sous Claude ou sous Codex : un point
d'entrée par outil, une fiche qui dit ce que chacun sait faire et ne sait pas faire, et un
comportement identique partout. Ce qui se propose, s'exécute ou se valide ne dépend pas de l'outil.
Gemini a son emplacement, pas encore essayé.

Et si les fichiers texte vous lassent, un **écran de lecture** facultatif : une page qu'on ouvre
d'un double-clic, sans rien installer, qui montre en tête ce qui attend votre décision, avec la
recommandation de l'agent. Avec un coordinateur, une seconde page, la **vue de coordination**,
montre toute l'équipe. Ni l'une ni l'autre ne remplace rien ni n'écrit rien. Une instance sans elles
fonctionne à l'identique.

## Ce que ça n'est pas

Ce n'est pas une garantie mécanique. L'agent écrit ses propres règles et note ses propres scores.
La méthode ne rend pas la complaisance impossible, elle la rend **visible** à qui relit. Elle
suppose que vous relisiez.

Lisez [`DOCTRINE.md`](DOCTRINE.md) avant de confier un vrai travail à votre agent, et notamment sa
section « Ce que compagnon ne prétend pas ». C'est le document qui décide si la méthode vous
convient.

## Pour qui

Un opérateur solo ou une petite équipe qui travaille tous les jours avec un agent sur un métier
réel, et qui en a assez de réexpliquer la même chose. Il faut accepter deux choses : relire ce que
l'agent écrit, et accorder l'autonomie vous-même, un cran à la fois.

## Ce qu'il y a dans le dépôt

| Chemin | Contenu |
|---|---|
| `DOCTRINE.md` | **La méthode.** Les principes, ce qu'elle ne prétend pas, et pourquoi c'est du texte |
| `INSTALLATION.md` | Comment installer à la main, et l'étape qui fait échouer les installations |
| `INSTALLATION-ASSISTEE.md` | La procédure que suit l'agent quand on lui demande d'installer (méthode 1). Écrite pour lui, pas pour vous |
| `MIGRATIONS.md` | Comment une instance en service rattrape une nouvelle version, avec ou sans dépôt local |
| `CHANGELOG.md` | L'historique des versions, **la seule source du numéro de version** |
| `LICENSE` | CC BY 4.0, et ce que la licence couvre exactement |
| `PUBLICATION.md` | Les règles d'écriture du gabarit, pour qui le fait évoluer |
| `FORMAT.md` | La part du format que l'écran de lecture interprète, donc ce qu'on ne casse pas sans le savoir |
| `template/` | Le gabarit canonique : les fichiers stériles, à instancier, dont `template/hotes/`, une fiche courte par outil où l'agent tourne (Claude, Codex, Gemini), et `template/noyau/`, les modules que l'agent ne lit qu'au moment où il en a besoin (travail sans poste, coordination, paire, sous-agents…) |
| `entrees/` | Les points d'entrée `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, à poser à la racine du projet : le fichier que chaque outil charge au démarrage |
| `hotes/` | Les guides de service : où l'agent travaille et ce qui le lance quand vous n'êtes pas là, service par service (Google Drive, tâches programmées de Claude, automations de Codex en essai). Recopiés dans `procedures.md` à l'installation du travail sans opérateur |
| `ecran/` | Les vues, **facultatives**, à ouvrir d'un double-clic : l'écran d'une instance (`compagnon.html`) et la vue de coordination d'une équipe (`coordination.html`) |

> `template/` est écrit **depuis la doctrine**, jamais copié depuis une instance en exploitation :
> aucune donnée client ne peut s'y trouver. Seule la partie « Du gabarit » des fiches de
> `template/hotes/` rapporte ce que des instances ont constaté sur un outil, sans nom ni donnée,
> avec la date. Les zones à remplir sont marquées, et chaque fichier
> porte un exemple **fictif** signalé comme tel, à supprimer au premier vrai cas.

## État

Avant la 1.0.0. La doctrine est dégagée d'instances en exploitation réelle chez WEBDIGIT srl, sous
Claude, et à l'essai sous Codex depuis octobre 2026. Des questions de doctrine restent ouvertes,
listées en fin de `DOCTRINE.md` : elles se tranchent avant la 1.0.0.

**Le numéro de version courant se lit dans [`CHANGELOG.md`](CHANGELOG.md) et dans les étiquettes
git, et nulle part ailleurs.** Aucun autre fichier ne le duplique, y compris celui-ci : c'est compagnon P7
appliqué au dépôt lui-même, après l'avoir vu diverger en une seule journée.

## Licence

**Creative Commons Attribution 4.0 International (CC BY 4.0).** Voir [`LICENSE`](LICENSE).

Vous pouvez lire, copier, adapter et redistribuer cette méthode, **y compris commercialement**, à
condition de créditer WEBDIGIT srl et de fournir un lien vers la licence.

**Ce que vous écrivez dans votre instance vous appartient.** Les règles que votre agent apprend, vos
erreurs consignées, vos cas et vos décisions d'autonomie ne sont pas couverts par cette licence.
Instancier le gabarit ne vous oblige à rien publier, et ne place aucune obligation sur votre travail
quotidien. L'attribution ne concerne que la redistribution ou l'adaptation de la **méthode
elle-même**.

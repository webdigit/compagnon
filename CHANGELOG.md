# Changelog

Toutes les évolutions notables de **compagnon** sont consignées ici.
Format inspiré de Keep a Changelog. Versionnement sémantique.

Ce que versionne ce numéro : **tout ce dépôt**, soit la doctrine, le gabarit, la documentation et la
licence. Pas les instances : chacune déclare dans son `VERSION.md` la version dont elle est née, et
ne la change qu'en migrant explicitement.

**Ce fichier et les étiquettes git sont la seule source du numéro de version.** Aucun autre document
ne le duplique, pour qu'il ne puisse pas diverger (P7).

## [0.60.0] - 2027-01-02

### Ajouté

- **L'agent règle seul les choix courants** (`noyau/delegations.md`, « Choix courants » ;
  `capabilities.md`). Un choix interne, réversible et recommandé n'attend plus l'opérateur : l'agent
  l'applique, l'inscrit et le dit. Clients, argent, engagements, envois, sites en ligne, suppressions,
  droits et grades restent à l'opérateur. Le doute aussi.
- **`choix-courants.md`** : chaque choix réglé ainsi, avec le geste qui le défait. Facultatif, lu par
  AIOS (FORMAT.md, contrat 10).

### Changé

- **Une session d'une seule mission vide aussi la file** (« Intégration de la file » ;
  `noyau/en-paire.md`, « La relève légère »). Une session qu'AIOS ouvre pour la file seule ne crée
  aucun dépôt.
- **Le pilote tranche le choix courant qu'un membre ne peut pas trancher seul**
  (`noyau/maintenance-pilote.md`).

Non prouvé : aucune instance n'a encore tourné avec cette version. Le tri entre courant et réservé est
un jugement de l'agent : ce sont les premières annulations qui diront s'il est juste.

### Pourquoi le NOYAU ne change pas

`noyau/delegations.md` est déjà lu dès qu'une délégation est active, et il prime dans ses limites sur ce
que le NOYAU laisse à l'opérateur (§0, point 3). Rien à recoller (R9).

### La leçon

Une délégation qui ne fait que ranger laisse l'opérateur seul décideur de tout le reste, petits choix
compris. Une équipe entière attendait ainsi des réponses que chaque agent recommandait déjà. Et une
file que seule une session complète vide grossit dès que les sessions deviennent courtes.

## [0.59.0] - 2026-12-29

### Changé

- **L'agent peut confier plus qu'une lecture** (`noyau/sous-agents.md`, « Le travail confié » ;
  fiches `hotes/`, section « Les sous-agents »). De lui-même, quand c'est utile, il confie à un
  sous-agent un morceau délimité de sa tâche : lire, chercher dans des sources publiques, préparer un
  premier jet, un comparatif ou un calcul, relire à froid. Trois conditions : le morceau est
  délimité, il se fait sans la mémoire de l'agent, et il coûte plus à faire qu'à vérifier.
- **Ce qui ne bouge pas** : un sous-agent n'écrit nulle part, n'envoie rien, ne décide rien, ne parle
  à personne et ne reçoit pas la mémoire. L'agent vérifie, reprend et répond du résultat.
- **La fiche d'hôte pose la question** au début d'une tâche longue. Elle disait comment confier,
  jamais d'y penser.

Non prouvé : aucune instance n'a encore confié autre chose qu'une lecture. Sous Codex et Antigravity,
aucune n'a lancé de sous-agent.

### Pourquoi le NOYAU ne change pas

Le module et la fiche d'hôte suffisent : la fiche est lue à chaque session, le module sur son
déclencheur (R9). Rien à recoller.

### La leçon

Ce qui protège n'est pas la nature du travail confié, c'est qui écrit, qui décide et qui vérifie.
Tant que ces trois-là restent à l'agent, un premier jet ne risque pas plus qu'une liste.

## [0.58.0] - 2026-12-28

### Changé

- **Un accord épuisé sort du registre** (`noyau/delegations.md`, « Tri de volume » ;
  `capabilities.md`). Un accord donné pour un cas unique n'est jamais remplacé par un autre : exécuté,
  il n'ouvrait plus rien, et aucune règle ne le laissait sortir. Une instance portait dix-neuf de ces
  lignes, soit tout son dépassement. Elles sortent désormais à cinq conditions, lues sur la ligne et
  au journal.
- **Le registre relève de « Tri de volume ».** Le bandeau demandait une validation ligne par ligne,
  la délégation sortait sans demander, et rien ne disait lequel primait. La délégation prime, pour
  les seules lignes remplacées ou épuisées. `retirée`, la validation ligne par ligne revient.
- **`VERSION.md` peut descendre sous cinq lignes d'historique** quand elles suffisent à dépasser le
  plafond. La dernière reste toujours.
- **`capabilities.md` est allégé d'un quart** (nouveau module `noyau/capacites.md`). Le texte du
  gabarit y pesait plus de 20 Ko sur les 24 du plafond : une instance dont le registre ne porte que
  des ouvertures en vigueur dépassait sans remède. Ce qui sert à chaque session reste, en plus court ;
  ce qui sert à compter un grade ou à tenir le registre part dans le module, repris tel quel.
  Aucune règle ne change, aucune n'est retirée.

Non prouvé : aucune instance n'a encore fait ce tri, ni tourné avec le module.

### Pourquoi le NOYAU ne change pas

Son §5 laisse ces sorties à l'opérateur, et son §0 (point 3) dit qu'une délégation active l'emporte
sur ce qu'il lui laisse. La règle vit donc dans le module des délégations (R9).
Le nouveau module, lui, est déclenché par `capabilities.md`, lu à chaque session. Rien à recoller.

### La leçon

« Remplacé » n'est pas la seule façon de ne plus servir. Une règle de sortie qui n'en connaît qu'une
garde pour toujours tout ce qui s'éteint autrement. Et un plafond se mesure gabarit compris : si le
mode d'emploi le remplit, c'est la mémoire de l'instance qui déborde.

## [0.57.0] - 2026-12-27

### Ajouté

- **Le modèle se choisit dans l'agent** (`template/modele.md`, FORMAT section 5ter, contrat 9). Une
  ligne par IA, `automatique` par défaut. L'opérateur choisit dans AIOS, qui écrit la ligne et la lit
  à chaque ouverture de session. Un modèle qui n'est pas, ou plus, disponible : la ligne revient à
  `automatique`, avec la trace de ce qui a été retiré.

Non prouvé : aucune instance n'a encore tourné avec un modèle choisi ainsi. Hors d'AIOS (tâche
programmée, conversation ouverte ailleurs), rien ne lit ce fichier : l'IA y garde son propre réglage.

### Pourquoi le NOYAU ne change pas

L'agent ne choisit pas son modèle : quand il lit sa première ligne, le modèle est déjà lancé. Le
lecteur de ce réglage est le programme qui ouvre la session. Rien à recoller.

### La leçon

Un réglage rangé dans l'outil se perd dès qu'on change d'ordinateur. Rangé chez l'agent, il le suit.
Et un nom qui périme ne s'écrit pas dans un gabarit : on y écrit où le poser, et ce qui se passe
quand il ne vaut plus rien.

## [0.56.0] - 2026-12-27

### Changé

- **Gemini passe par Antigravity** (`entrees/GEMINI.md`, `template/hotes/gemini.md`). La fiche
  décrivait Gemini CLI, que Google a remplacé par Antigravity CLI (`agy`) le 18/06/2026 pour les
  comptes gratuits et Google One. Ses lignes sur les sous-agents de Gemini CLI sont retirées.
- **Un seul hôte, même quand deux points d'entrée sont chargés.** Antigravity lit `GEMINI.md` et
  aussi `AGENTS.md`, qui dit « Hôte : Codex ». La ligne `Hôte` de `GEMINI.md` dit désormais qu'elle
  l'emporte. `AGENTS.md` et `CLAUDE.md` ne changent pas.

Rien de tout cela n'est prouvé : aucune instance n'a encore tourné sous Antigravity.

### Pourquoi le NOYAU ne change pas

Il renvoie déjà à la fiche que nomme le point d'entrée. Rien à recoller.

### La leçon

Un fichier par outil suppose que chaque outil ne lit que le sien. Dès qu'un outil lit aussi celui du
voisin, chaque fichier reste juste et l'ensemble se contredit.

## [0.55.0] - 2026-12-21

### Changé

- **La mise à jour par le pilote aboutit sans opérateur** (`noyau/en-paire.md`, `noyau/maintenance-pilote.md`,
  `capabilities.md`). Le 21/12/2026, Vincent a ouvert sept missions `U` ; les membres ont tous répondu
  qu'ils ne pouvaient pas migrer depuis leur tâche, faute de « Remplacement sans opérateur ». L'accord
  coché dans AIOS (« peut le mettre à jour ») vaut désormais l'accord d'écrire la migration, et elle
  seule, même sans opérateur. Un hôte qui ne sait pas réécrire répond `attend un hôte qui écrit`, et
  AIOS ouvre la session de mise à jour du membre sur le poste.

### Pourquoi le NOYAU ne change pas

L'exception vit dans le module que la mission `U` fait lire (R9). Rien à recoller.

### La leçon

Un accord qui ne lève pas la seule barrière qui compte n'est pas un accord. La capacité ouvrait la
migration, et une règle plus générale la refermait aussitôt sans que personne s'en aperçoive avant
le premier essai réel.

## [0.54.0] - 2026-12-21

### Changé

- **Les champs que le code lit ont une forme fixe** (FORMAT.md, contrat 8). AIOS lisait au mot près
  des tableaux Markdown, et une colonne renommée ou une cellule reformulée par un agent suffisait à
  faire disparaître un grade, une version ou une décision en attente, sans que rien ne le dise.
  - `VERSION.md` : l'en-tête passe en lignes `Clé : valeur` (`Version courante : 0.54.0`).
  - `capabilities.md`, « Grades actuels » : une ligne par compétence,
    `Compétence : … · Grade : … · Depuis le : … · Accordé par : …`.
  - Les tableaux qu'AIOS lit par le nom de leurs colonnes gardent leurs colonnes, mais leurs
    intitulés sont figés, rappelés par un bandeau : points chauds, « En attente d'une décision »,
    registre, délégations, « Les membres », « Mes paires ».
  - Des valeurs exactes : `en attente` seul dans la cellule `Décision` du registre, `décision` ou
    `attente` pour un point chaud, `oui` ou `non`, `pilote` ou `exécutant`.
- **L'écran** lit les deux formes : les lignes `Clé : valeur`, et les tableaux d'avant en repli.

### Pourquoi le NOYAU ne change pas

La forme est rappelée là où l'agent écrit, en bandeau au-dessus du champ, et contrôlée par le
Docteur d'AIOS. Rien à recoller.

### La leçon

Le Markdown reste le bon format pour un agent et pour celui qui le relit. Ce qui cassait, c'était
la part que le code lit, écrite comme si personne ne la lisait. Elle tient maintenant en peu de
clés, de forme fixe, et un contrôle dit tout de suite quand elle dérive.

## [0.53.0] - 2026-12-21

### Ajouté

- **La réunion d'équipe.** Une fois par semaine, AIOS réunit le pilote et ses membres pour tirer
  de ce qui a marché et de ce qui a bloqué des bonnes pratiques communes. Nouveau module
  `noyau/reunion.md` : le pilote lit les rapports (jamais la mémoire des membres), propose au plus
  cinq leçons, chacune appuyée sur un cas réel cité, puis applique le verdict du **Responsable
  qualité** d'AIOS, une session à part qui challenge chaque leçon avant adoption. L'opérateur ne
  reçoit qu'un résumé à lire, sans décision.
- **`bonnes-pratiques.md`**, chez le pilote seul : la liste commune, plafonnée (en ajouter une, c'est
  en retirer ou en fusionner une), avec le cas d'origine de chaque pratique, son statut (`en essai`
  chez un ou deux membres, puis `généralisée`) et ses réunions. Retirées : archivées, jamais
  effacées.
- **« Retour d'expérience »** dans `report.md` : au plus trois cas qui ont marché et trois qui ont
  bloqué, datés et référencés, et les bonnes pratiques appliquées ou gênantes. Des faits, pas des
  règles (`noyau/rapport.md`, point 9bis).
- **Capacité « Bonnes pratiques de l'équipe »**, verrouillée par défaut, ouverte par un reçu AIOS
  (`bonnes-pratiques-…json`) ou par l'opérateur, agent par agent : un accord donné une fois.
- `noyau/coordination.md`, point 14 : la réunion n'est pas une tournée.

### Pourquoi le NOYAU change

Deux lignes au §0, point 3 : le déclencheur du module doit être lu avant le module, chez le membre
comme chez le pilote (R9).

### La leçon

Une consigne du coordinateur ne peut jamais dicter une règle à un membre (`noyau/en-paire.md`).
Une pratique commune ne pouvait donc ni passer par une consigne, ni entrer dans `learned-rules.md`
sans une validation de l'opérateur à chaque fois. Elle vit à part, comme une méthode qui cède devant
la mémoire du membre, ouverte par un accord unique, et gardée honnête par un cas réel et un regard
qui ne l'a pas écrite.

## [0.52.0] - 2026-12-20

### Ajouté

- **Les répliques du salon.** Nouveau fichier `repliques.md` : six à huit petites phrases de huit
  mots au plus, drôles, tirées du rôle de l'agent, de ses compétences et de ses soucis du moment.
  AIOS en affiche une au hasard dans la bulle de l'agent quand il se repose au salon du Plateau.
  L'agent l'écrit lui-même et le renouvelle tous les quatorze jours : NOYAU §0, point 7bis (le
  déclencheur), nouveau module `noyau/salon.md` (quoi, ce qui n'y va jamais, comment). Décoratif :
  ni mémoire, ni canal, rien au journal ni au score.
- Garde-fou : ces lignes s'affichent à l'écran, que l'opérateur peut partager. Aucun nom de client
  ou de personne, aucun montant, aucune consigne, aucun grade présenté comme un fait, aucun emoji.
- AIOS n'écrit toujours rien chez l'agent : il lit `repliques.md`, et sans lui la bulle reste « … ».

### La leçon

Une bulle qui parle sans rien dire finit par poser la question « à quoi ça sert ? ». La réponse la
plus simple était de laisser l'agent la remplir lui-même, avec ce qu'il sait de lui.

## [0.51.0] - 2026-12-20

### Changé

- **Le pilote relance un membre dont une réponse attend d'être relevée.** `noyau/coordination.md`,
  point 5, liste désormais les motifs d'une relance : rapport périmé ou absent, passe du jour sans
  rapport, et, nouveau, une réponse du coordinateur (mission `D`, `C` ou `U`) déposée après le
  dernier passage du membre, même si son rapport est encore valable. La consigne demande seulement
  la relève. Limites inchangées : une par membre et par jour, jamais pendant un passage en cours,
  rien d'écrit chez le membre.
- **Une tâche qui ne tourne plus se signale.** Point 2 : sans horaire, désactivée, ou sans
  déclenchement depuis plus de deux fois son intervalle, le coordinateur la met en tête de son
  rapport, avec ce qui attend chez le membre. Remettre un horaire reste le geste de <OPÉRATEUR>.
- NOYAU inchangé. Une condition locale de « Relance seule » qui limite les motifs l'emporte
  toujours : la migration la signale, l'opérateur dicte l'ajout s'il le veut.

### La leçon

Un rapport à jour ne dit pas qu'une réponse a été lue. Vincent avait neuf points en attente chez des
membres dont les rapports étaient valables, et dont les relèves ne tournaient plus depuis quatre
jours : la règle ne regardait que la fraîcheur du rapport.

## [0.50.0] - 2026-12-20

### Changé

- **Le pilote relance lui-même ses membres pendant sa tournée.** Avec la capacité « Relance
  seule » ouverte pour un membre, le coordinateur ne déclenchait la tâche de ce membre que depuis
  un run de sa propre tâche programmée. La tournée qu'AIOS lance à son ouverture, sur l'ordre de
  <OPÉRATEUR>, vaut maintenant ce run : une session dont la demande commence par
  `[tournée du pilote · AIOS` relance aux mêmes conditions (une par membre et par jour, jamais
  pendant un passage en cours, consigne à l'en-tête fixe, vérifiée deux fois). Si la session n'a
  aucun moyen de déclencher, le pilote liste les relances qu'il aurait faites.
  `noyau/coordination.md`, point 5. NOYAU inchangé. **Non prouvé** : qu'une session de terminal
  lancée par AIOS sache déclencher la tâche programmée d'un membre.

### La leçon

Un nouveau moyen de lancer une session (la tournée d'AIOS, 0.49.x) se relit contre chaque règle
qui dit « seulement depuis » : Vincent a refusé de relancer, à raison, parce que la règle ne
connaissait que sa tâche programmée.

## [0.49.1] - 2026-12-20

### Changé

- **README en anglais** : `README.md` est désormais la version anglaise, pour une audience
  internationale ; la version française passe dans `README.fr.md`. Un lien en tête de chacune mène
  à l'autre. L'anglaise prévient que la doctrine, le gabarit et la procédure d'installation restent
  en français, et garde les mots que l'agent reconnaît (« clôture », « Mets-toi à jour. »,
  `retirée`) avec leur traduction entre parenthèses. `template/` inchangé.
- **README, Compagnon AIOS** : les deux versions présentent l'application de supervision. « À quoi
  ça ressemble » gagne une capture du Plateau (agents fictifs, `images/aios-plateau.png`) ; « Aller
  plus loin » gagne une section : le Plateau, le Docteur, le pilote qui tranche la maintenance et
  met ses membres à jour d'un clic, la tournée quotidienne, l'installation depuis l'app Claude
  (Windows ou macOS) et le bouton qui installe Claude CLI. La section équipe dit ce que le pilote
  peut faire pour ses membres (0.48.0, 0.49.0).

### La leçon

Une version qui ajoute un geste à l'opérateur se relit aussi depuis le README (0.45.1) : depuis la
0.48.0, ces gestes passent par AIOS, que le README ne nommait qu'en passant.

## [0.49.0] - 2026-12-19

### Ajouté

- **Le pilote met ses membres à jour, sur un clic de <OPÉRATEUR>.** La mission `U` et la capacité
  « Mise à jour à la demande du coordinateur » existaient, mais s'ouvraient par un accord dit à
  chaque agent. Elles s'ouvrent maintenant aussi par un reçu AIOS `mise-a-jour-pilote-…json`, posé
  chez le membre et chez le pilote, sur le modèle de la maintenance par le pilote (0.48.0). Ce qui
  attend un accord pendant une migration l'attend toujours.
- **Toute migration archive d'abord ce qu'elle remplace** (`noyau/migration.md`, §6bis, point
  4bis), dans `_archive/migration/<de>-vers-<à>-<date>/`, et se défait d'un mot de <OPÉRATEUR>.
  Vaut aussi pour une migration demandée par l'opérateur.

### Pourquoi le NOYAU change (R9)

Le déclencheur du §0, point 3, nomme le nouveau reçu : sans lui, le membre ne lirait pas le module
qui l'interprète. Le reste est dans les modules. Le NOYAU prend 32 octets.

### La leçon

Une migration sans opérateur n'est acceptable que si elle se défait. Origine : JC, 19/12/2026 :
« Est-ce que Vincent pourra faire les migrations vers la 0.49, 0.50, etc. »

## [0.48.0] - 2026-12-19

### Ajouté

- **La maintenance par le pilote** (`noyau/maintenance-pilote.md`, nouveau module ; capacité
  « Maintenance par le pilote » au niveau 1 de `capabilities.md`). Agent par agent, <OPÉRATEUR>
  laisse son coordinateur trancher à sa place ce que la 0.47.0 lui laissait encore : les sorties
  sur accord d'un fichier trop lourd, le doublon de synchronisation qui diffère, la consolidation
  d'une règle non active (la garder ou l'archiver), la relance d'une maintenance qui n'avance pas.
  Le membre soumet ces points par une mission `D` ; le pilote répond par une consigne de
  maintenance. Jamais un grade, une capacité, une règle active, une fusion de règles, une zone
  manuelle, une action vers l'extérieur ni une suppression ; jamais la maintenance du pilote
  lui-même. Chaque décision s'inscrit des deux côtés et se défait d'un mot ; une correction de
  l'opérateur referme la capacité.
- **L'autorisation se donne d'un clic dans AIOS** : un reçu `maintenance-pilote-…json` posé dans
  `decisions-operateur-aios/`, chez le membre et chez le pilote. Le membre le lit au démarrage et
  ouvre lui-même sa capacité. Aucune ligne à recopier, aucun terminal à ouvrir.

### Pourquoi le NOYAU change (R9)

Une phrase au §0, point 3 : le déclencheur du module, qui doit être lu avant lui, et la précision
que cette consigne va au-delà du travail, que le NOYAU borne partout ailleurs. Le reste est dans
le module, `noyau/en-paire.md` et `noyau/coordination.md`. Le NOYAU prend 214 octets.

### La leçon

Une autorisation difficile à donner n'est jamais donnée. La « consigne du coordinateur » demande
deux lignes à écrire à la main, une de chaque côté : elle sert peu. Celle-ci se donne d'un clic, et
c'est l'agent qui l'inscrit. Origine : JC, 19/12/2026 : « il faut que ce soit aussi très très
facile dans le AIOS d'autoriser le pilote à faire des actions sur les agents ».

## [0.47.0] - 2026-12-19

### Ajouté

- **Quatre délégations** (`capabilities.md`, « Délégations » ; `noyau/delegations.md`), actives par
  défaut, et qui s'appliquent aussi sans opérateur dès que l'hôte sait remplacer un fichier :
  - **Doublons de synchro** : une variante identique au vrai fichier (`report (1).md`…) part dans
    `_archive/` sous `-doublon-` ; pour `report.md`, la plus ancienne des deux. Un vrai conflit
    reste à l'opérateur ;
  - **Intégration de la file** : `_a-integrer/` s'intègre même la nuit. Ce qui demande l'avis de
    l'opérateur (statut, grade, zone manuelle, fichier cible changé, contradiction) devient un
    point chaud `décision` instruit, au lieu de bloquer le dépôt. Chaque dépôt part tel quel dans
    `_archive/`. Suspendue à la première correction de l'opérateur ;
  - **Règles dormantes** : une règle `hypothèse` ou `provisoire` sans usage depuis 60 jours passe
    `archivé`, motif « sans usage », et revient d'un mot. Seule délégation qui change un statut ;
  - **Découpe préparée** : `noyau-local.md`, la fiche d'hôte, `principles.md`, `equipe.md`,
    `paire.md` au-dessus du plafond. Ce qui recopie le NOYAU mot pour mot sort seul ; le reste est
    préparé en un point chaud `décision` avec sa recommandation.

### Changé

- **Tri de volume** part dès le plafond (+0 %), au lieu du double, et la nuit aussi.
- **Le plafond de la fiche d'hôte** (NOYAU §5, tableau du budget) porte sur sa partie « Constaté
  ici ». « Du gabarit » vient du dépôt et compte au total, comme le NOYAU, sans se signaler.

### Pourquoi le NOYAU change (R9)

Trois phrases, qui doivent être lues avant le module ou à la place d'un geste : au §0, point 3, une
ligne `active` l'emporte, dans ses limites, sur ce que le NOYAU fait proposer, déposer ou laisser à
l'opérateur (sans elle, le NOYAU interdisait à un run de nuit ce que la délégation lui permet) ; au
§5quater, « Intégrer », point 4, l'intégration qui se fait avant la lecture de `capabilities.md`
apprend qu'elle ne s'arrête plus ; au §5, le tableau du budget est le seul endroit où vit le plafond
de la fiche d'hôte. Le NOYAU prend 325 octets et reste au-dessus de son plafond, où il était déjà.

### La leçon

Une maintenance que l'opérateur doit faire lui-même ne se fait pas. Chez un agent réel, le
19/12/2026 : 26 dépôts en attente, des fichiers à trois et quatre fois leur plafond, des doublons de
synchronisation, et une consolidation qui attendait. Tout ce qui range sans juger passe à l'agent ;
seul ce qui change le sens reste à l'opérateur, et lui arrive instruit. Origine : JC, 19/12/2026 :
« sur toute cette maintenance de base, que l'agent soit le plus autonome possible ». Le plafond de
la fiche d'hôte, lui, a été remonté par un deuxième agent : la partie « Du gabarit » de
`hotes/claude.md` pesait 14 610 octets pour un plafond de 12 Ko, et le NOYAU lui interdisait d'en
rien sortir.

## [0.46.0] - 2026-12-18

### Ajouté

- **Les délégations** (`capabilities.md`, nouvelle section « Délégations » ; `noyau/delegations.md`,
  nouveau module) : une décision qui revient toujours dans les mêmes termes, l'opérateur l'accorde
  une fois pour toutes. L'agent l'applique au démarrage, juste après le contrôle
  des tailles (§0, point 3quater), donc avant le compte des points `décision`. Il le dit en une
  ligne à l'ouverture et au journal. Deux lignes au gabarit, `active` par défaut, que l'opérateur
  retire en écrivant `retirée` dans leur `État` : **Intégration** (les
  conditions de « Remplacement sans opérateur » remplies, l'agent ouvre la capacité lui-même et la
  referme à la première correction) et **Tri de volume** (un fichier au-delà du double de son
  plafond : ce qui sort sur accord sort aussi, le plus ancien d'abord, jusqu'à repasser sous le
  plafond, au lieu de proposer la séance de volume). Jamais délégués : un grade, un statut, une
  zone manuelle, une action vers l'extérieur, une suppression. L'agent n'écrit jamais dans la
  section.
- **README** : « Bien s'en servir » gagne la délégation.
- **Les Instructions-pointeur** (`entrees/INSTRUCTIONS-PROJET.md`) : à coller une fois dans les
  Instructions d'un projet claude.ai, à la place du NOYAU complet. Le nom de l'agent, le chemin du
  dossier, la liste des fichiers à lire en entier, et l'arrêt si l'un manque. L'agent lit le NOYAU
  et `noyau-local.md` dans le dossier à chaque session : plus rien à recoller après une migration.
  `noyau/recollage.md`, `noyau/migration.md` (point 6), `hotes/claude.md`, `INSTALLATION.md`
  (étapes 4 et 5) et `entrees/README.md` le connaissent. Le collage complet reste la voie prouvée,
  et la seule pour un projet dont les sessions n'ont pas le dossier. AIOS les copie tous deux en un
  clic.

### Corrigé

- **`CLAUDE.md` n'importe plus que le NOYAU et `noyau-local.md`.** Claude Code plafonne à 150 000
  caractères `CLAUDE.md` et ses imports ; une instance en service les dépassait (NOYAU,
  spécificités et fiche d'hôte longues) et Claude Code l'a annoncé à l'ouverture. Le README et la
  fiche d'hôte restent dans la liste à lire, sans import. `hotes/claude.md` note le plafond.

Le seuil porte un nombre que l'opérateur peut changer (dépôts, pourcentage au-dessus du plafond),
directement ou en le demandant à l'agent, depuis AIOS par exemple : l'agent écrit alors la valeur
dictée, et rien d'autre.

La colonne `Où en est`, réécrite par l'agent à chaque démarrage, dit à quelle distance est le
seuil : `3 sur 5` dépôts sans correction, ou le fichier le plus chargé et son dépassement. C'est une
lecture datée, recomptée à chaque fois sur les journaux, jamais une source : la règle R7 tient.

Actives par défaut, à la demande de JC : une délégation qu'il faut activer à la main dans
chaque instance ne fait gagner du temps à personne. Le défaut accorde, l'opérateur retire.

Le pointeur vient d'une plainte de JC : recoller NOYAU et spécificités dans chaque projet, à chaque
migration, est le geste le plus pénible du gabarit, et le plus souvent oublié. `CLAUDE.md` montrait
déjà qu'une session sur un dossier lit sa mémoire elle-même : le pointeur fait de même depuis le
champ Instructions. Il reste à l'essai tant qu'un agent ne l'a pas tenu en service. Le NOYAU n'a
pas bougé pour lui (R9) : tout tient dans les modules, la fiche d'hôte et les points d'entrée.

### Pourquoi le NOYAU change (R9)

Deux déclencheurs, qui doivent être lus avant le module : au point 3 du §0, une ligne `active` fait lire
`noyau/delegations.md` ; au point 3quater, la délégation « Tri de volume » remplace la proposition de
séance. Le détail est dans le module. Pour compenser, la phrase du point 3quater sur la taille du
NOYAU sort : le tableau du §5 dit déjà la même chose. Le NOYAU prend 25 octets net et reste au-dessus
de son plafond de 85 Ko, où il était déjà.

### La leçon

Une décision que l'opérateur accorde à chaque fois n'est plus une décision : c'est une file
d'attente. Le gabarit demandait son accord au bon moment, mais à chaque fois, et les décisions en
attente prenaient plus de temps qu'elles n'en valaient. Origine : JC, 18/12/2026 : « quand on arrive
à 5 intégrations, on ne demande plus et on intègre. Quand on arrive à +100 % du poids de fichier, on
fait le tri ».

## [0.45.1] - 2026-12-18

### Changé

- **README** : il rattrape ce que les versions 0.28.0 à 0.45.0 ont changé pour l'opérateur.
  « Bien s'en servir » gagne le parcours discussion (une simple question ne coûte pas une séance), la
  décision instruite (ligne `Recommandation`, séance de cinq, réponse par codes) et la date de
  verdict. « Aller plus loin » gagne, côté équipe, le canal de décision, la consigne déléguée, la vue
  de coordination et le membre en lecture seule ; et deux modules : la paire (P18) et la lecture
  confiée aux sous-agents. « Ce que fait compagnon » gagne la famille d'une erreur, la
  recommandation au tableau de bord, la paire et la vue de coordination. Le tableau du dépôt nomme
  `template/noyau/` et les deux vues d'`ecran/`. Aucun nombre recopié (R7).
- **README, « À quoi ça ressemble »** : deux captures, l'écran d'une instance et la vue de
  coordination, prises sur les états d'exemple fictifs d'`ecran/`. Dossier `images/`.

### La leçon

La leçon de la 0.25.1 ne tient pas d'elle-même : de la 0.28.0 à la 0.45.0, les versions ont changé
ce que l'opérateur peut faire sans que le README bouge. Une version qui ajoute un geste à
l'opérateur se relit aussi depuis le README.

Origine : remarque de JC, 18/12/2026, et une demande reçue sur LinkedIn : « un site vitrine ou
des captures d'écran pour voir rapidement ce que l'outil propose ».

## [0.45.0] - 2026-12-15

### Ajouté

- **La famille d'une erreur** (`mistakes.md`, nouveau champ `Famille`) : `conception`,
  `vérification` ou `désalignement`, d'après Cemri et al. (2025). L'agent la pose, l'opérateur
  peut la corriger. Les définitions vivent au bandeau de `mistakes.md`, lu à chaque session. La
  passe de contrôle compte les erreurs et les récidives par famille (NOYAU §4bis, point 11).
  `Catégorie` reste un champ de mots-clés libres. L'écran lit le nouveau champ (`FORMAT.md`).
- **La date de verdict** (NOYAU §6quater, point 5bis) : un essai ou une mission de paire peut
  porter `Date de verdict : <date> · <critère>` dès sa création. À la date, une seule décision :
  continuer, ajuster ou abandonner, sur la mesure du critère. Les dates échues entrent dans la
  ligne d'ouverture du §0, point 3quinquies, sans rappel nouveau. `noyau/en-paire.md` (ligne de la
  demande), `noyau/rapport.md` (point 10bis), bandeau d'`operational-state.md` (pas de colonne
  nouvelle).

### Pourquoi le NOYAU change

R9 : la famille se pose à chaque erreur, et §1 est lu avant tout module ; la date de verdict se
mesure en séance de décision (§6quater) et s'annonce à l'ouverture (§0). Les définitions et le
détail vont dans `mistakes.md`, `operational-state.md` et les modules.

## [0.44.0] - 2026-11-02

### Ajouté

- **La lecture confiée** (`noyau/sous-agents.md`, nouveau module ; fiches `hotes/`, section « Les
  sous-agents ») : sur un hôte qui en offre, l'agent peut confier une lecture lourde et mécanique à
  un sous-agent, souvent sur un modèle moins coûteux. Jamais une écriture, jamais un jugement,
  jamais sa mémoire. Le brief est autoportant et chaque fait revient avec sa source. Ce qui revient
  est une piste : un échantillon recoupé pour une liste, une contre-preuve complète pour une
  absence (compagnon P14). Un type de sous-agent n'est un verrou que si la fiche le prouve ;
  sinon l'interdit d'écrire tient par le brief, et l'agent ne prétend pas le contraire. Le module
  ne nomme aucun modèle : chaque fiche dit lesquels existent chez son hôte. Pas une capacité : aucun grade, aucune ligne au
  registre ; l'opérateur la ferme d'un mot ou par `noyau-local.md`.
- **Fiches d'hôte** : Claude (l'outil `Agent`, ses modèles, aucun type en lecture seule, `fork`
  qui n'économise rien) ; Codex (sous-agents, modèle par réglage, bac à sable hérité, aucun type en
  lecture seule) ; Gemini (sous-agents par défaut, modèle par agent, lecture seule possible par la
  liste `tools` d'un agent posé par l'opérateur). Codex et Gemini : lignes non prouvées, tirées de
  la documentation de l'hôte, à constater au premier usage.

### Pourquoi le NOYAU ne change pas (R9)

Seul l'hôte sait s'il offre des sous-agents : le déclencheur va dans la fiche d'hôte, lue en entier
avant le rituel, et la migration la remplace sans recollage. Le NOYAU de la 0.43.0 compte
85 352 octets, au-dessus de son plafond de 85 Ko (1 Ko = 1 000 octets) : rien n'y entre tant qu'il
n'est pas revenu dessous.

### La leçon

Une instance a proposé d'elle-même de confier ses lectures, et l'a bien bornée, à un mot près : elle
promettait qu'un sous-agent sans outil d'écriture dans sa consigne ne pourrait pas écrire. Un
interdit écrit dans un brief n'est pas un outil retiré. Origine : JC, 02/11/2026.

## [0.43.0] - 2026-11-01

### Ajouté

- **Les heures prises à l'outil** (NOYAU §5, « Les heures » ; `noyau/sans-poste.md`,
  `noyau/en-paire.md`, `noyau/rapport.md`) : un nom de fichier horodaté ou un en-tête se copie
  depuis l'horloge de l'outil, juste avant d'écrire, jamais de mémoire.
- **Le recollage par AIOS** (`noyau/recollage.md`) : AIOS reconstruit la copie (NOYAU rempli puis
  `noyau-local.md`), la pose, et contrôle les deux marqueurs plus le dernier paragraphe modifié.
  Sans AIOS, l'opérateur colle comme avant. L'agent prépare, il ne pose pas.
- **Un geste refusé par l'hôte** (fiches `hotes/`, `noyau/coordination.md`) : deux refus du même
  geste dans le même contexte le désactivent jusqu'à un essai avec l'opérateur.
- **L'échéance de sortie des observations** (NOYAU §3, §4bis point 10, `operational-state.md`) :
  une observation sans second cas au bout de trente jours sort vers « Clos », sans devenir une
  hypothèse.
- **La mission de correction** (`noyau/en-paire.md`) : un pilote qui constate une erreur de fond
  chez son exécutant ouvre une mission (`correction-<sujet>`) : ligne fausse, preuve, vérification.
  L'exécutant corrige son rapport et son `mistakes.md`. Le pilote n'écrit jamais chez lui.

### Pourquoi le NOYAU change (R9)

Trois consignes seulement, chacune au moment où la décision se prend : nommer un fichier (§5),
lire « Observations » (§3), constater un recollage incomplet. Le reste va dans les modules et
les fiches d'hôte.

### La leçon

Un geste qui se répète parce que rien ne le clôt (recoller, retenter, garder une observation,
corriger en silence, inventer l'heure) n'est pas un oubli : c'est une sortie qui manquait. Origine :
JC et Vincent, 01/11/2026.

## [0.42.0] - 2026-11-01

### Ajouté

- **La ligne `**Recommandation :**`** (NOYAU §6quater, point 3 ; rappel au §0, point 5) : toute
  décision soumise à l'opérateur, où qu'elle soit posée (conversation, séance, rapport, dossier
  d'échange), porte la recommandation de l'agent sur sa propre ligne, au libellé fixe. Sans
  recommandation, la ligne dit « aucune » et pourquoi.
- **La colonne `Recommandation` des points chauds** (`operational-state.md`, NOYAU §6quater,
  point 1) : écrite dès qu'une `décision` naît, mise à jour à chaque mouvement, `sans objet` pour
  une `attente`. Contrat d'écran : colonne facultative en sixième position (`FORMAT.md`).
- **Écran** (`ecran/compagnon.html`) : la recommandation s'affiche sous chaque point `décision`.

### Pourquoi le NOYAU change (R9)

Une question posée en conversation n'est gouvernée par aucun module : le seul texte lu à cet
instant est le NOYAU. Le changement tient en quelques lignes du §0 et du §6quater.

### La leçon

La recommandation n'était exigée qu'en séance et ne s'écrivait nulle part : elle se reconstruisait
à chaque fois, se perdait entre deux sessions, et aucun outil ne pouvait l'afficher. Origine : JC,
01/11/2026, pour le suivi des décisions dans Compagnon AIOS.

## [0.41.0] - 2026-10-26

### Ajouté

- **La consigne déléguée** (`noyau/en-paire.md`, `noyau/coordination.md` point 12) : si l'opérateur
  le délègue, membre par membre et des deux côtés (« Consignes du coordinateur » au registre du
  membre, colonne `Consignes` d'`equipe.md`), une consigne du coordinateur vaut sa décision sur le
  travail du membre. Missions `C`. Elle choisit ce que le membre fait, jamais ce qu'il a le droit de
  faire. Retrait d'un mot, dans l'une ou l'autre conversation.
- **La chaîne des questions** (`noyau/en-paire.md`, « La consigne du coordinateur », point 7) :
  ce qu'une mission `C` fait demander au membre va au coordinateur, et à lui seul. Il tranche ce que
  sa délégation couvre et porte le reste à l'opérateur. Exception : l'opérateur présent dans la
  conversation du membre.
- **Installation** : la question des consignes (`INSTALLATION.md`, étape 4 ;
  `INSTALLATION-ASSISTEE.md`, questions 9bis et 4ter) ; la question du canal de décision au module
  équipe (4bis), qui manquait depuis la 0.37.0.

### Modifié

- **DOCTRINE** : P12 (les exceptions, déléguées par l'opérateur), P16 (le quatrième geste, la
  chaîne des questions), P18 (un décideur seulement par délégation).
- **`noyau/en-paire.md`, point 10 du canal** : une décision prise en direct chez le membre
  s'applique tout de suite.

### La leçon

Une décision déjà prise par l'opérateur coûtait trois allers-retours, et ce coût revenait à chaque
décision : le canal fait pour l'épargner le sollicitait davantage. Origine : JC, 26/10/2026, cas
Vincent et Amandine.

## [0.40.0] - 2026-10-25

### Ajouté

- **Une réponse « ok » dans la vue de coordination** (`ecran/coordination.html`) : chaque décision
  qui peut descendre par le canal porte une case « ok », qui suit la recommandation de l'agent. Les
  cases cochées donnent un texte à coller dans la conversation du coordinateur, une ligne par point :
  `Comptoir · D02 · Remise Bertin : ok`. La vue copie ce texte dans le presse-papier et le montre ;
  elle n'écrit rien et n'envoie rien.
- **La raison, quand la case manque** : « à trancher dans sa conversation » (pas de canal),
  « pas encore posé en D » (aucune mission ne l'attend), « pas de recommandation à suivre ».

### Modifié

- **`noyau/en-paire.md`, point 6** : le coordinateur reconnaît ces lignes et recopie à chaque
  membre les siennes, telles quelles.
- **`noyau/en-paire.md`, point 7** : le membre accepte un point désigné par son sujet, tel que son
  rapport l'écrit, et plus seulement par son numéro dans la demande.
- **`FORMAT.md`, section 12** : la mention « posé en `D<NN>` » devient contractuelle, et la règle
  des cases est écrite.

### Pourquoi

Avec plusieurs agents, suivre une recommandation demandait de retrouver chaque point dans la
conversation du coordinateur et de le désigner par le numéro de son lot, que la vue ne connaît pas.
Un bouton qui écrirait la décision dans un fichier aurait ouvert un chemin où un accord passe hors
conversation : le canal exige les mots de l'opérateur, datés, dans la conversation du coordinateur.
La case ne tranche donc rien. Elle prépare les mots, et c'est le collage qui en fait une décision.

Le numéro d'un point dans le rapport (`#`) n'est pas celui de son lot : le membre numérote sa
demande à part. La ligne désigne donc le point par sa mission et son sujet, et le point 7 l'accepte.
Le NOYAU ne change pas (R9).

Leçon : une vue peut préparer une décision, jamais la porter. Ce qui en fait une décision, c'est
l'endroit où l'opérateur la dit.

Origine : JC, 25/10/2026, sur `coordination.html` : un bouton « ok » pour les recommandations de
l'agent.

## [0.39.0] - 2026-10-25

### Ajouté

- **Le parcours discussion** (`noyau/discussion.md`, NOYAU §0 point 0) : avec l'opérateur, une
  session qui porte sur la mémoire, le fonctionnement ou le projet, sans cas ni action, lit la fiche
  d'hôte, les quatre mémoires d'apprentissage et `operational-state.md`, puis fait les points 3ter,
  3quater et 3quinquies. Le reste s'ouvre quand la question le concerne. Dans le doute, ou si
  `_a-integrer/` n'est pas vide : rituel entier.
- **La bascule** : une action hors de la conversation, une affirmation sur les droits actuels, une
  demande d'autonomie, un cas, un topo, une passe, une séance, une migration, une mission ou une
  consigne d'un autre agent font passer au rituel entier avant le geste. `capabilities.md` ne
  s'ouvre jamais seul.
- **La clôture légère étendue** à la discussion : une seule ligne, rien d'écrit, `report.md`
  intact. Une liste fermée de cas impose la clôture complète. Une observation n'en est un que si
  elle mérite sa ligne O (§3).
- **`operational-state.md`, ligne « Registre de `capabilities.md` »** : `en attente` ou
  `rien en attente`, sans recopier les demandes ni leurs dates. La discussion en tire son rappel.

### Modifié

- **NOYAU §5bis** : son corps passe tel quel dans `noyau/rapport.md`, lu avant d'écrire `report.md`.
  Il ne reste au NOYAU que le renvoi, comme pour le §5ter.
- **NOYAU §0 point 6** : le bloc `MISE À JOUR MÉMOIRE` reste obligatoire, sauf clôture légère.

### Assoupli, et dit tel quel

En discussion, le point 3 du §0 ne se fait pas : pas de recalcul des échéances, pas d'inscription
des évaluations devenues dues, pas de date dans `Rappels`. Le rappel dit seulement qu'une attente
était enregistrée à la dernière lecture du registre. C'est un affaiblissement de compagnon P13 borné
à ce parcours : tout travail passe par le rituel entier, qui refait le calcul.

### Pourquoi

Une question simple sur le projet payait le rituel d'un cas de travail, puis la chaîne de clôture
entière : l'entretien du système passait devant le service rendu. Le NOYAU change parce que le choix
du parcours se fait avant qu'aucun module ne soit lu (R9) : il ne porte que le déclencheur et ses
deux exclusions. Il était à son plafond ; le déplacement du §5bis paie l'ajout et laisse de la marge,
sans relever le plafond.

Leçon : un parcours court n'est sûr que si sa sortie est une liste fermée et que le doute renvoie au
parcours long. L'index par compétence, proposé en même temps, a été écarté : il ajoutait une
dépendance dont la fiabilité restait à démontrer.

Origine : échange de JC avec Vincent sous Codex, 25/10/2026, puis relecture.

## [0.38.0] - 2026-10-25

### Ajouté

- **La vue de coordination** (`ecran/coordination.html`) : toute l'équipe d'un coordinateur sur une
  page. En tête, les décisions attendues de chaque agent sur une seule liste, puis les échéances
  « À faire » par date, les dépassées marquées. Ensuite les demandes d'autonomie et les évaluations
  dues, puis une ligne par agent : dernier passage, état, validité du rapport, version du gabarit,
  relation au coordinateur. Un clic ouvre le rapport recopié. Les décisions d'abord, comme l'écran
  d'une instance (15/09/2026).
- **`_ecran/equipe.js`** : son transport, réécrit par le coordinateur à chaque passage. `equipe.md`,
  le rapport du coordinateur et celui de chaque membre, entiers et verbatim. Aucune mémoire de
  membre : la vue sait ce que les rapports disent, rien de plus (compagnon P12).
- **`noyau/coordination.md`, point 11** : quand et comment le réécrire ; un membre sans rapport y
  figure quand même, avec la raison.
- **`equipe.md`** : le membre en lecture seule. Il entre pour être vu, jamais pour être relancé ni
  recevoir de décision. C'est ce qui donne à l'opérateur la vue de tout son parc.
- **`FORMAT.md`, section 12** (contrat 7), et trois constats faits sur une équipe réelle, section 11.

### Pourquoi

L'écran d'une instance montre un agent. Avec quatorze agents, l'opérateur n'avait plus de vue
d'ensemble : il devait ouvrir chaque écran pour savoir ce qui l'attendait. Le coordinateur lisait
déjà tous les rapports à chaque passage ; la vue ne fait que poser sur une page ce qu'il lit. Le
NOYAU ne change pas : la consigne vit dans le module lu sur déclencheur.

Origine : JC, 25/10/2026 : « Cela commence à faire beaucoup d'agents et je n'ai pas de vue complète.
À partir du moment où j'ai un coordinateur, il faudrait proposer une vue de coordination. »

## [0.37.0] - 2026-10-25

### Modifié

- **Le canal de décision s'ouvre par la relation** (`noyau/en-paire.md`, NOYAU §5octies) : un membre
  dont les Instructions nomment son coordinateur, avec l'adresse du dossier d'échange de celui-ci, a
  le canal ouvert. Plus aucune ligne de `paire.md` n'est nécessaire, ni chez le membre ni chez le
  coordinateur. Il se ferme d'un côté ou de l'autre : « Son dossier d'échange » à `aucun` chez le
  membre, `Décisions` à `non` dans `equipe.md`.
- **NOYAU, « Où vit le dossier »** : un champ « Son dossier d'échange » sous « Coordonné par ».
- **NOYAU §0 point 3sexies, §5sexies, §5octies, §6quater point 7** : le canal de décision ne dépend
  plus de `paire.md`.
- **`equipe.md`** : colonnes `Décisions` et `Ce qu'il m'adresse`.
- **`paire.md`** : la colonne `Décisions` et le rôle `aucun` sortent. Une ligne de `paire.md` ne sert
  plus qu'à une vraie paire.
- **`noyau/coordination.md`, point 10** : le canal se lit dans `equipe.md`.
- **DOCTRINE, P18** : pourquoi la relation suffit, et ce qui place le coordinateur au-dessus d'un
  pilote.
- **`PUBLICATION.md`, R9** : un changement va dans un module, sauf s'il ne peut pas.

### Pourquoi le NOYAU change (R9)

La condition d'application de §5octies, la relève du §0 et l'exception de §5sexies doivent être lues
avant le module : elles disent s'il faut l'ouvrir. Le champ « Son dossier d'échange » doit être de la
main de l'opérateur, et seules les Instructions le sont. Tout le reste est dans les modules.

### La leçon

La 0.36.0 ouvrait le canal par une ligne de `paire.md`, des deux côtés. Or c'est une zone manuelle :
l'opérateur devait passer dans la conversation de chaque membre pour l'écrire, alors que le canal
existe pour lui éviter ces passages. Un coordinateur a refusé à juste titre de faire descendre un
accord explicite, faute de cette ligne. La relation était pourtant déjà déclarée deux fois, de la
main de l'opérateur. Une troisième déclaration n'ajoutait aucune sûreté.

Origine : JC, 25/10/2026 : « un coordinateur devrait avoir des droits supérieurs au pilote. Par
rapport aux agents qu'il contrôle. »

## [0.36.0] - 2026-10-25

### Ajouté

- **Le canal de décision** (`noyau/en-paire.md`, NOYAU §5octies) : les questions qu'un membre
  soumettrait à l'opérateur en séance montent chez son coordinateur par une mission `D` du dossier
  d'échange. L'opérateur tranche une fois, dans la conversation du coordinateur, pour toute
  l'équipe. Le coordinateur recopie sa décision mot pour mot, le membre l'applique, accords compris,
  et clôt par une revue `accepté`. Même fichiers, même relève, même frein, même rangement que la
  paire : rien de nouveau à apprendre.
- **`paire.md`** : colonne `Décisions` (`je lui pose mes questions`, `il me pose ses questions`,
  `non`), et `Mon rôle` peut porter `aucun`.
- **`noyau/coordination.md`, point 10** : le coordinateur transmet, il ne tranche jamais ; son
  rapport liste les décisions transmises et leur état, les accords en premier.
- **La mise à jour demandée par le coordinateur** (`noyau/en-paire.md`) : le coordinateur ouvre
  seul une mission `U` chez un membre en retard de version ; le membre migre si sa capacité « Mise à
  jour à la demande du coordinateur » est ouverte, et sa réponse rapporte ce que l'opérateur doit
  faire lui-même, que le coordinateur regroupe pour toute l'équipe.
- **`capabilities.md`**, niveau 1 : cette capacité, verrouillée par défaut, toutes compétences.
- **DOCTRINE, P18** : « Un guichet, jamais un décideur ».

### Modifié

- **NOYAU §5sexies** : une troisième exception, la décision transmise par le coordinateur.
- **NOYAU §5septies et §6quater, point 7** : le coordinateur lit aussi le sous-dossier qu'un membre
  lui adresse ; la séance d'un membre passe par son coordinateur quand le canal est ouvert.

### La leçon

Avec plusieurs agents, l'opérateur passait de conversation en conversation pour trancher, et les
questions sans issue s'y mêlaient aux vraies. Un coordinateur qui ne lit que des rapports pouvait
les voir, pas les faire trancher. Il manquait un chemin de retour. Plutôt qu'un mécanisme de plus,
le dossier d'échange de la paire le porte déjà : chacun écrit chez soi, l'autre vient lire, la
preuve exigée est la phrase de l'opérateur. « Un accord rapporté n'est pas un accord » garde sa
force partout ailleurs : ici, c'est l'opérateur qui a ouvert le canal, membre par membre.

Origine : JC, 25/10/2026 : « tout puisse remonter au niveau du coordinateur et c'est au niveau du
coordinateur que je gère ça ».

## [0.35.0] - 2026-10-25

### Ajouté

- **Ranger une mission close** (`noyau/en-paire.md`, NOYAU §5octies) : chaque agent déplace ses
  propres fichiers d'une mission close dans `_clos/` de son sous-dossier d'échange. L'exécutant
  range dès qu'il a lu la clôture, le pilote quand l'exécutant a rangé, le relais en dernier. Rien
  ne s'efface, rien ne s'écrit ailleurs.

### Modifié

- **La relève** ne liste pas `_clos/` ; **le numéro d'une mission** compte les missions rangées.
- **`noyau/coordination.md`, point 9** : le relais range ses compléments en dernier.

### La leçon

Sans rangement, chaque relève listait toutes les missions jamais menées, alors qu'une mission close
ne sert plus qu'à la recherche. Supprimer aurait effacé des preuves (P5) ; ranger garde tout et ne
laisse sous les yeux de la relève que ce qui vit. L'ordre exécutant, pilote, relais vient de la
règle « chacun écrit chez soi » : si le pilote rangeait d'abord, l'exécutant ne verrait jamais la
revue qui clôt sa mission.

Origine : JC, 25/10/2026, sur le poids à venir des dossiers d'échange.

## [0.34.0] - 2026-10-25

### Ajouté

- **La double recopie** (fiche `hotes/claude.md`, guide `hotes/google-drive.md`, procédure « Lire
  intégralement ») : la lecture exacte d'un petit fichier du Drive sans poste. Le base64 et le texte
  de `read_file_content` sont recopiés dans le shell, l'un décodé, l'autre restauré ; la lecture est
  exacte si les deux concordent, avec la taille du listage et le marqueur. Recettes `restaurer.py` et
  `comparer.py` dans la procédure.
- **Tests L11 à L14** au guide Google Drive.

### Modifié

- **Le seuil est connu** : une sortie d'outil de plus de 50 000 caractères part dans un fichier
  (documentation de l'hôte), soit environ 37 Ko de fichier par `download_file_content`. Il ne se
  règle pas. La question L9 est close.
- **Ce que rend `read_file_content`** : liste des caractères échappés complétée (`-`, `.`, `<`, `]`),
  retraits de début de ligne réduits eux aussi, dernier retour à la ligne retiré.
- **« Ne recopie jamais un base64 entier »** devient : une recopie seule ne prouve rien, la double
  recopie si. Le contrôle de queue reste, pour décider seulement.
- **Le connecteur ne donne aucune empreinte** (`md5Checksum` absent) : constaté et écrit.

### La leçon

Sans poste, un petit fichier était plus difficile à lire exactement qu'un gros : son base64 arrive
dans la conversation, et la règle interdisait de le recopier, faute de pouvoir prouver la copie. Le
Drive n'offre que la taille comme preuve. La preuve vient donc d'ailleurs : deux recopies de deux
formes différentes du même fichier ne se trompent pas au même endroit.

Origine : Amandine (Triage Email Siftbox), qui ne parvenait pas à tout lire en session cloud ;
tests de JC et Claude, 25/10/2026.

## [0.33.0] - 2026-10-24

### Ajouté

- **La relève légère** (`noyau/en-paire.md`, NOYAU §5octies) : une tâche programmée dédiée à la
  relève d'une paire, facultative, dont le texte commence par « Relève de paire ». Elle lit
  `paire.md` et les derniers fichiers d'échange, rien d'autre. Rien pour l'agent : elle s'arrête
  sans rien lire ni écrire, et surtout sans réécrire `report.md`. Une mission en attente : rituel
  complet.
- **`INSTALLATION-ASSISTEE.md`**, « À part : poser une paire », question 5 : le texte de cette tâche.

### Modifié

- **NOYAU §0, point 0**, et **§5quinquies** : la relève légère passe avant la prise en charge sans
  poste, seule exception à « lire `noyau/sans-poste.md` avant tout le reste ».
- **`paire.md`**, « Ma cadence » ; **`NOYAU-pourquoi.md`**, §5octies.

### La leçon

En 0.32.0, la relève ne se faisait qu'au début des runs habituels de l'agent. Un exécutant qui
tourne une fois par jour faisait d'une mission de cinq échanges une affaire d'une semaine. Une tâche
dédiée règle la cadence, à deux conditions : ne pas payer la lecture de toute la mémoire à chaque
passage à vide, et ne pas effacer le dernier vrai rapport par un rapport vide.

Origine : JC, 24/10/2026, en préparant la première paire réelle (Vincent pilote, Amandine
exécutante).

## [0.32.0] - 2026-10-24

### Ajouté

- **compagnon P18 : en paire, chacun écrit chez soi et lit chez l'autre** (`DOCTRINE.md`). Deux
  instances travaillent ensemble sur un même travail, l'une pilote, l'autre exécute. Un projet, un
  agent. Chacune publie dans son propre dossier d'échange, un sous-dossier par collègue, et chaque collègue
  ne relève que le sien. Un agent peut avoir plusieurs paires. Le chantier n'est à
  personne. La boucle s'accorde d'emblée, une revue de pair est une observation, un frein l'arrête à
  trois refus de suite.
- **Module paire, facultatif** : `template/paire.md` (zone manuelle), `template/noyau/en-paire.md`
  (NOYAU §5octies) : trois lieux, le dossier d'échange (nommage, en-tête, marqueur), la mission et
  sa preuve exigée, la relève sans fichier d'état, le frein et l'escalade, le relais, ce qui arrive
  d'un collègue.
- **NOYAU** : couche « Paire », §0 point 3sexies (la relève), §5octies (déclencheur et interdits),
  `paire.md` dans la lecture de run et son budget, le marqueur des fichiers d'échange (§0, point 1).
- **NOYAU §5sexies** : la demande du pilote, seconde exception bornée à côté de la relance.
- **`noyau/coordination.md`, point 9** : le relais d'une paire, depuis le rapport du pilote seul.
- **`INSTALLATION-ASSISTEE.md`** : « À part : poser une paire », une fois dans chaque projet, et les
  capacités de relais chez le coordinateur.

### Modifié

- **DOCTRINE, P12** : le dossier d'échange, seule extension de ce qui sort d'une instance ; deux
  exceptions bornées à « une consigne d'agent est une proposition ».
- **`NOYAU-pourquoi.md`** : §5octies. **`template/README.md`** : couche PAIRE.

### La leçon

Le modèle n'a pas été conçu, il a été relevé. Sur un projet de l'opérateur, deux agents de code
tenaient depuis quatre jours un dossier d'échange (quarante et une missions, un fichier toutes les
quatre minutes en médiane), relevé seul toutes les cinq minutes. Il tenait parce que tout ce qui
engage restait derrière l'accord de l'opérateur. Il lui manquait trois choses que compagnon savait
déjà : un frein (une mission y a produit quarante-sept fichiers), une autorité qui ne glisse pas vers
le pair (la revue reste une observation), et une frontière entre la mémoire et ce qu'on publie. La
première version de la conception faisait écrire un agent chez l'autre ; c'est l'opérateur qui a
retourné le sens : chacun écrit chez soi.

Origine : JC, 24/10/2026, à partir d'une évaluation d'Orca écartée comme modèle. Quinze décisions
prises une à une le même jour (page Notion « Module collaboration entre pairs (handoff) »).

## [0.31.0] - 2026-10-16

### Modifié

- **NOYAU §1** : le passage d'une erreur à `corrigée` revient à l'agent. C'est un constat qui ne
  desserre rien : incident réparé, règle **ou procédure** écrite qui le prévient. Il le dit au bloc
  de fin de session, et ne le demande pas. Sans opérateur, il passe par le dépôt, et s'intègre sans
  question (§5quater, « Intégrer », point 4). Le passage à `résolue` reste à l'opérateur.
- **NOYAU §5, « Ce qui sort sans nouvel accord »** : le dossier d'une erreur `corrigée`, sa fiche
  restant en place.
- **NOYAU §5, la rotation** : une seconde rotation est permise dans la session, limitée à ce que
  l'opérateur vient d'y trancher.
- **`mistakes.md`**, **`learned-rules.md`** : bandeau et schéma alignés ; une fiche ou une règle
  tient en 1 Ko environ.
- **DOCTRINE, P4** : les deux passages n'ont pas le même auteur.

### Ajouté

- **NOYAU §6quater, point 4bis** : les candidates à `résolue` forment une seule décision, un tableau
  (erreur, cas comparable daté, recommandation) auquel l'opérateur répond en un message.
- **NOYAU §4bis, « La revue de la semaine »** : rotations sur accord et tableau des `résolue`, en un
  message. Proposée au rituel (§0, point 3ter) au-delà de sept jours, tue s'il n'y a rien à
  présenter. Date dans « Entretien » d'`operational-state.md`.
- **NOYAU §5, « La taille d'une entrée »** : 1 Ko environ, le récit au journal.

Remontées C5 et C6 de l'instance Vincent (16/10/2026). Les plafonds ne changent pas.

## [0.30.0] - 2026-10-12

### Modifié

- **NOYAU réécrit en phrases courtes** : une consigne par phrase, conditions, portées, ordres et
  renvois gardés. 113,3 Ko → 80,0 Ko, 36 263 → 25 862 jetons (-29 %, tokenizer Claude du
  SDK 0.34.2). Chaque section vérifiée consigne par consigne par un relecteur distinct.
- **Budget** (§5) : NOYAU compté pour 85 Ko au plus, lecture de session 247 Ko au plus.
- **§0, point 0** : une relance se reconnaît à une ligne `[consigne de` dans un message du run, pas
  seulement dans le premier (elle arrive à la suite du texte de la tâche).
- **§6** : les modules de `noyau/` et `NOYAU-pourquoi.md` ne se modifient pas en local.

### Ajouté

- **`NOYAU-pourquoi.md`** : les justifications du NOYAU, sous le même numéro de section, lues à la
  demande. Il ne commande rien.
- **`noyau/`, modules lus sur déclencheur** : `ecran.md` (§5ter), `sans-poste.md` (§5quinquies),
  `relance.md` (§5sexies, suite), `coordination.md` (§5septies), `migration.md` (§6bis, suite). Le
  NOYAU garde pour chacun un talon : quand le lire, et ce qui doit rester toujours présent.
- **`template/README.md`** : les deux nouvelles entrées dans le tableau des fichiers.

## [0.29.0] - 2026-10-12

### Ajouté

- **NOYAU §5, « Ce qui sort sans nouvel accord »** : ce que l'opérateur a déjà tranché sort de la
  lecture de run sans lui redemander, dès qu'un fichier dépasse son plafond. Cela couvre une erreur
  `résolue` dont le passage renvoie à sa décision, une règle `archivé`, l'historique d'un statut
  (les statuts antérieurs empilés sous le statut en cours), les progressions d'objectif remplacées et
  l'historique de `VERSION.md` au-delà de cinq lignes. Le registre de `capabilities.md` reste sur
  accord : c'est une zone manuelle.
- **NOYAU §6quater, point 9, « Le volume »** : un fichier resté au-dessus de son plafond porte un
  point chaud `décision` « Volume ». Ce que sa séance présente se prépare d'avance : la liste de ce
  qui sortirait sur accord, et les questions de consolidation, une par famille (erreurs candidates à
  `résolue`, erreurs de même cause racine, règles provisoires).
- **Escalade** (NOYAU §0, point 3quater) : au-delà du double du plafond depuis plus de sept jours,
  la séance de volume se propose en tête de session. L'opérateur peut la reporter d'un mot.
- **Budget des instructions** (NOYAU §5) : `noyau-local.md` plafonné à 12 Ko, le NOYAU compté (70 Ko
  visés, compté pour 70 au plus), et une lecture de session de 232 Ko au plus, mémoire et instructions comprises.

### Modifié

- **NOYAU §0, point 3quater** : la sortie de ce qui est tranché se fait sans demander, avec
  l'opérateur, ou sans lui si « Remplacement sans opérateur » est ouvert et la couvre ; sinon, elle
  se prépare au dépôt. `noyau-local.md` est contrôlé ; le NOYAU
  est compté sans alerte.
- **NOYAU §4bis, point 7, et bloc de fin de session** : `ROTATION automatique | sur accord`, et une
  ligne `VOLUME` qui dit ce qui a été fait et ce qui attend.
- **NOYAU §5quater** : un run sans opérateur fait la part tranchée de la rotation seulement si
  « Remplacement sans opérateur » est ouvert, et la prépare sinon. À l'intégration, une rotation
  préparée applique sa part tranchée sans question (point 4bis).
- **`mistakes.md`** : la ligne `Statut` tient en une ligne (statut en cours, date, renvoi) ; un
  statut remplacé part au journal. Le passage à `résolue` se propose, l'opérateur le tranche.
  L'exemple fictif suit le schéma.
- **`capabilities.md`**, catalogue : « Remplacement sans opérateur » couvre aussi la part tranchée
  d'une rotation. Sur une instance existante, l'élargissement attend la confirmation de l'opérateur.
- **Bandeaux** de `learned-rules.md`, `objectives.md`, `VERSION.md`, `operational-state.md` (points
  chauds) et `noyau-local.md` : ce qui sort sans nouvel accord, le point « Volume », le plafond des
  spécificités.

### Coût

- Le NOYAU passe de 109,0 à 113,3 Ko. Sa réécriture en phrases courtes est prévue en 0.30.0.

## [0.28.1] - 2026-10-10

### Modifié

- **Écran `compagnon.html`, contrat 6** : colonnes `Type` et `Depuis` des points chauds lues ;
  seules les `décision` comptent, sous « décisions à prendre » ; les `attente` s'affichent à part ;
  une décision de plus de trente jours est marquée « revue due ». Colonne `Recommandation` du
  rapport affichée. Lecture inchangée pour une instance sans ces colonnes.
- **`FORMAT.md`** : contrat 6, et la lecture du type et de l'ancienneté d'un point chaud.

## [0.28.0] - 2026-10-10

### Ajouté

- **Principe P17**, « Une décision se présente instruite, ou elle ne se présente pas » : le temps de
  l'opérateur est la ressource la plus rare de la méthode ; ce que l'agent lui soumet est une
  question fermée, vérifiée à la source, avec options, recommandation et coût du report.
- **NOYAU §6quater, « La séance de décision »** : points chauds typés (`décision`, `attente`),
  vérification à la source avant présentation, décision instruite, séance de cinq au plus avec
  réponse par codes inscrite mot pour mot, âge de revue à trente jours, plafond de dix décisions
  ouvertes qui ne retient ni demande ni évaluation.
- **NOYAU §0, point 3quinquies** : le compte des décisions ouvertes au rituel, en une ligne.

### Modifié

- **`template/operational-state.md`** : points chauds en cinq colonnes, `Type` et `Depuis` ajoutées
  à la fin, et bandeau complété.
- **`template/report.md`** : colonne `Recommandation` à la fin de « En attente d'une décision ».
- **`FORMAT.md`** : vocabulaire figé `Type d'un point chaud` ; colonnes nouvelles déclarées
  facultatives. Contrat de l'écran inchangé (version 5).

### Origine

Une instance en service, le 10/10/2026 : seize points chauds, dont six dépassés, deux déjà faits et
trois sans choix à faire, réglés en une séance de questions fermées.

## [0.27.0] - 2026-10-08

### Ajouté

- **NOYAU §5, « Aucun emoji »** : aucun fichier du périmètre du marqueur n'en porte. Définition
  par blocs Unicode, suppression d'un emoji trouvé, mot de remplacement sur accord quand il porte
  seul un sens, rien dans `_archive/`. Ligne `EMOJI RETIRÉ`.
- **NOYAU §5, « Une lecture incomplète »** : elle se constate fichier par fichier, après toutes les
  voies ; tout ce qui est lisible se lit ; un fichier incomplet ne fonde rien ; aucun qualificatif
  d'état (« en retard », « à faire », « urgent », « sans réponse »…) sur ce qui n'a pas été recoupé
  avec la mémoire ; deux sessions de suite incomplètes sur un même fichier sont un défaut à
  remonter. Ligne `LECTURE INCOMPLÈTE`.
- **NOYAU §5, « La lecture de run et son budget »** : la liste des fichiers lus à chaque session,
  un plafond par fichier (12 à 40 Ko) et 150 Ko en tout, ce qui sort à la rotation et ce qui ne sort
  jamais, la rotation en cinq étapes avec l'opérateur vers un fichier de rotation sous
  `_archive/ai-memory/<AAAA-MM>/`. Lignes `ROTATION` et `VOLUME`.
- **NOYAU §0, point 3quater** (tailles au rituel), **§4, gâchette (d)** (trop gros après rotation :
  consolidation), **§5bis, point 11** (le non recoupé va dans « Non couvert »).
- **Section « Rotations »** dans huit fichiers de `template/` ; **fiche et dossier** d'une erreur
  dans `mistakes.md`.
- **Fiche `hotes/claude.md`** : sortie longue enregistrée en fichier, lire pour décider et lire pour
  réécrire, contrôle de queue, recherche des emojis. **`hotes/google-drive.md`** : cause de la
  lecture qui coupe, où arrive le contenu, procédure de lecture réécrite en deux branches, tests L1
  à L7 et questions L8 à L10. **Modèle de `procedures.md`** : la lecture sans poste y vit.

### Changé

- **Le gabarit ne porte plus d'emoji** : statuts de `capabilities.md` (`OUVERT`, `DEMANDÉ`,
  `VERROUILLÉ`, `SUR ACCORD`), bloc `MISE À JOUR MÉMOIRE`, bandeaux, installation.
- **NOYAU §5, contrôle 1 de la réécriture complète** : la lecture doit être brute ; un texte rendu
  par un outil ne fonde jamais une réécriture.
- **NOYAU §0 point 1, §5quinquies point 5 et tableau du repli** : toutes les voies, dans leur ordre,
  avant de conclure ; la taille n'est jamais un motif.
- **NOYAU §4bis, point 7** : le volume se mesure, en octets, contre des plafonds.
- **NOYAU §5quater, dépôt** : « ce que tu as lu » porte la taille et la voie de chaque fichier.
- **Bandeaux** d'`operational-state.md`, `learned-rules.md`, `mistakes.md`, `examples.md`,
  `objectives.md`, `procedures.md`, `capabilities.md`, `VERSION.md` : leur plafond et ce qui sort.
- **`FORMAT.md`** : `_archive/` non transporté, fiche d'erreur, statuts sans emoji, section
  « Rotations » ignorée. Contrat inchangé (version 5).

### La leçon

Une consigne d'intégrité qui n'a pas de chemin pour être tenue produit l'abandon, pas la prudence.
Le NOYAU exigeait une lecture complète, marqueur compris, sans dire comment l'obtenir sur un fichier
de 144 Ko ni ce qu'on a le droit d'affirmer sans elle. Le run a donc fait les deux pires choses à la
fois : il n'a pas lu ce qui était lisible, et il a affirmé un retard qu'il ne pouvait pas recouper.
Les deux défauts tenaient au gabarit : la cause de la coupure était un caractère que le gabarit
posait lui-même dans ses statuts, et la mémoire grossissait sans plafond parce que « pénible »
n'est pas un seuil. Une voie de lecture ne s'inscrit qu'après avoir été essayée sur de vrais
fichiers : la consigne précédente interdisait l'outil qui marche une fois les emojis retirés, et
recommandait celui dont la sortie ne peut pas être décodée quand le fichier est petit.

Origine : instance GESTION PLANNING, run planifié du 08/10/2026 (rapport `partiel`, faux retard sur
un dossier traité la veille), deuxième run de suite ; tests de lecture du même jour sur ses
fichiers, en lecture seule. Décisions de JC le même jour : aucun emoji dans les `.md`, tout emoji
détecté supprimé ; `read_file_content` pour lire, la voie brute pour réécrire ; aucune régression.

## [0.26.0] - 2026-10-06

### Ajouté

- **NOYAU §5, « Un nom altéré »** : l'agent rend lui-même son vrai nom à un fichier qu'une
  synchronisation a renommé (`report (1).md`), avec ou sans opérateur, quand huit conditions tiennent
  ensemble : session hors proposition seule, vrai nom absent, un seul porteur du marqueur, marqueur
  en dernière ligne, aucun provisoire, aucune autre écriture depuis 30 minutes (le fichier altéré
  compris), contre-preuve dans le stockage partagé (contenu identique), hôte qui renomme sans copier.
  Vérification des deux côtés, même identifiant. Lignes `RENOMMÉ` et `NOM ALTÉRÉ` au bloc de fin de
  session, entrée au journal.
- **NOYAU §5quater, étape 6 du remplacement** : un remplacement par le connecteur se vérifie aussi
  côté poste quand un poste est relié.
- **`hotes/google-drive.md`** : le « (1) » constaté malgré le nom provisoire, l'étape 10 de la
  procédure de remplacement, la procédure « Rétablir un nom altéré par la synchronisation (côté
  poste) ». **`hotes/README.md`** : les formes connues d'un nom altéré, par service.
- **Fiche `hotes/claude.md`** : renommer sans copier, sur le poste et par le connecteur ; une tâche
  dans le cloud ne voit pas les noms du poste.

### Changé

- **`capabilities.md`, niveau 1** : « Mise à jour de la mémoire » couvre le rétablissement d'un nom
  altéré, aux seules conditions du NOYAU §5.
- **NOYAU §5quinquies, point 6** : une variante qui coexiste avec le vrai nom fait replier, comme deux
  fichiers du même nom. Le tableau du repli renvoie au rétablissement.
- **NOYAU §0 point 1, §4bis point 9** : le marqueur porte le nom du fichier, et un écart se traite au
  §5.

### La leçon

Signaler ce qu'on sait réparer, c'est déplacer le travail sans le réduire. La 0.16.1 avait bien
séparé « trouver » (par le marqueur) de « réparer » (par l'opérateur), parce qu'on ne savait pas encore
ce qu'il fallait vérifier pour que la réparation soit sûre. Une fois les vérifications connues, les
laisser à l'opérateur ne le protège de rien : il les fait à la main, moins bien que l'agent, ou ne
les fait pas. Ce qui reste à l'opérateur, c'est le cas qui n'est pas net.

Origine : instance en service, `report.md` remplacé par une tâche programmée dans le cloud, retrouvé
`report (1).md` sur le poste le 06/10/2026 ; demande de JC le même jour.

## [0.25.2] - 2026-10-04

### Ajouté

- **README, « Aller plus loin »** : les deux modules facultatifs expliqués à qui arrive. Les tâches
  planifiées (ce que l'agent fait sans vous, ce qu'il vous laisse, les deux modes, où créer la tâche,
  où se trouve la mise en place). Le coordinateur et ses membres (ce qu'il lit et ne lit pas, la
  relance qui se gagne membre par membre, la seule consigne qu'un membre accepte, un seul niveau, la
  première relance autonome du 04/10/2026, la mise en place). Les deux puces de « Ce que fait
  compagnon » y renvoient.

### La leçon

Une capacité que le README ne nomme pas n'existe pas pour qui découvre la méthode. Le module équipe
et le travail sans opérateur étaient décrits pour l'agent qui les applique, pas pour l'opérateur qui
se demande s'il en a besoin.

Origine : remarque de JC, 04/10/2026, après la publication de la 0.25.1.

## [0.25.1] - 2026-10-04

### Changé

- **README** : l'installation assistée se fait aussi sous Codex (rien à coller, `AGENTS.md` suffit) ;
  l'agent pose les points d'entrée et récupère le gabarit à part ; la conversation d'installation
  s'arrête une fois l'agent posé. « Bien s'en servir » gagne deux usages : parler à l'agent dans ses
  conversations à lui, et un même agent sous plusieurs outils. « Ce que fait compagnon » gagne le
  travail sans opérateur et l'indépendance vis-à-vis de l'outil. Le tableau du dépôt et l'état sont
  remis à jour, sans nombre recopié (R7).

### La leçon

Une version qui change ce que l'opérateur doit faire change aussi le README. La 0.24.0 et la 0.25.0
avaient modifié l'installation et l'usage sans toucher au seul document que lit celui qui arrive.

Origine : remarque de JC, 04/10/2026, après la publication de la 0.25.0.

## [0.25.0] - 2026-10-04

### Ajouté

- **`hotes/codex-taches-planifiees.md`** : guide d'essai des automations de Codex. Elles tournent sur
  le poste, s'attachent à une conversation, et le test « unique » du 04/10 reposait sur une
  désactivation demandée par le texte, non constatée. Rien de prouvé ; six essais à mener.
- **NOYAU §5sexies, « Une autre conversation est un autre agent »** : même sur le même hôte, même si
  c'est celle qui a installé l'instance. Un accord rapporté n'est pas un accord : l'instance prépare
  et propose, elle n'exécute rien et n'écrit rien en mémoire sur sa foi.
- **NOYAU §5quinquies, « Sans poste veut dire deux choses à la fois »** : stockage et planificateur
  hors du poste. Un run lancé par un planificateur du poste est un run sans opérateur sur le poste.
- **`INSTALLATION-ASSISTEE.md`, étape 8** : une fois l'installation finie, l'installateur n'agit plus
  au nom de l'instance (ni tâche, ni automation, ni écriture, ni consigne relayée).
- **`INSTALLATION-ASSISTEE.md`, étape 5** : le dossier du projet n'est pas un clone git du gabarit.
- **Fiches d'hôte** : Codex (automations sur le poste, conversation cible, message venu d'une autre
  conversation, pas de travail sans poste établi) ; Claude (tâches Cowork dans le cloud à partir du
  06/10/2026).

### Changé

- **`INSTALLATION-ASSISTEE.md`, étape 1, route A** : le clone se fait toujours hors du dossier du
  projet ; si l'hôte ne permet d'écrire que dans le projet, routes B ou C. La règle 3 ne tolère plus
  dans le projet que le dossier décompressé de la route C.
- **`INSTALLATION.md`, étape 7** : « Le travail sans opérateur », en deux modes, sur le poste et sans
  poste ; seul le second est décrit ensuite.
- **`hotes/README.md`** : le catalogue dit la sorte et l'environnement de chaque guide.
- **`hotes/claude-taches-programmees.md`** : le changement d'offre annoncé pour le 06/10/2026, à
  revérifier.

### La leçon

L'agent installé a mieux tenu que celui qui l'installait. Léo a refusé deux fois un accord rapporté
par une autre conversation, ce que le gabarit attendait sans l'avoir écrit pour ce cas. La
conversation d'installation, elle, n'avait aucune limite écrite après la pose : elle a laissé un
clone du gabarit autour de la mémoire, puis créé elle-même la tâche que l'instance refusait. Une
consigne qui ne dit pas quand elle cesse de s'appliquer s'applique trop longtemps. Et « sans poste »
se disait d'un run, alors qu'il faut le dire de deux choses : où il travaille, et ce qui le lance.

Origine : instance d'essai Léo, première installation et premier test de tâche sous Codex,
04/10/2026, et proposition de Codex « séparer les guides d'hôte » du même jour. Décisions de JC le
même jour : limites de l'installateur, distinction poste / sans poste, fiche Codex complétée, guide
de tâches Codex écrit à partir de ce qui a été constaté.

## [0.24.0] - 2026-10-04

### Ajouté

- **`entrees/` : un point d'entrée par hôte**, `CLAUDE.md` (Claude sur un dossier), `AGENTS.md`
  (Codex), `GEMINI.md` (Gemini, non prouvé), à poser à la racine du projet. Les trois désignent les
  mêmes fichiers dans le même ordre et nomment la fiche de leur hôte. Ils ne portent rien de propre
  à l'instance : ce propre va dans `noyau-local.md`, lu par tous les hôtes.
- **`template/hotes/` : une fiche par hôte**, posée dans `ai-memory/hotes/`. Elle dit ce que l'hôte
  est : comment il est chargé, comment il lit un fichier en entier, comment il écrit, ce qu'il
  n'expose pas, chaque ligne avec son statut. Deux parties : « Du gabarit », remplacée en migrant,
  et « Constaté ici », tenue par l'instance et jamais touchée. Fiche Claude d'après les instances
  en service, fiche Codex d'après la première session sous Codex, fiche Gemini vide.
- **NOYAU, « Ta fiche d'hôte »** : la sienne se lit d'office, avant le rituel ; celle d'un autre
  hôte ne s'applique jamais, elle ne s'ouvre que pour être tenue. Elle complète le NOYAU pour un outil et ne le desserre jamais ; elle ne porte aucun
  jugement. Ce que le NOYAU demande et que l'hôte ne permet pas s'écrit non fait, avec la raison.
- **NOYAU §5bis, point 10** : l'en-tête et les titres de `report.md` sont un contrat. Toutes les
  clés du gabarit, aucune autre, `statut` dans ses valeurs ; les titres et les colonnes du gabarit,
  que l'écran et le coordinateur lisent par leurs mots et leur place. Le gabarit de `report.md` se
  lit à l'étiquette de `VERSION.md` ; à défaut, l'en-tête du rapport précédent s'il est conforme.
- **NOYAU §6bis, point 1ter** : avant chaque migration, les trois points d'entrée sont comparés au
  modèle, branche par branche (absent, conforme, ancien modèle, porteur de propre) ; le propre part
  dans `noyau-local.md` sur accord, l'ancien fichier dans `_archive/racine/`, vérifié par empreinte.
  §6bis point 3 dit où lire un point d'entrée à l'étiquette.
- **Journal des cas** : une ligne `Hôte` sous le titre.
- **`PUBLICATION.md`**, point 9 de la liste : les trois points d'entrée sont identiques, et leur diff
  compte comme celui de `template/`.

### Changé

- **NOYAU §0, point 1** : le périmètre du marqueur est rappelé là où il se contrôle. Les `.md`
  d'`ai-memory/`, sous-dossiers compris, le NOYAU et les dépôts ; rien hors du dossier.
- **NOYAU §0, point 7** : relire l'en-tête et les titres du gabarit avant d'écrire `report.md`.
- **NOYAU §5** : le dernier numéro de cas se tient sur la ligne `Dernier cas inscrit` de « Cas
  traités », mise à jour en place, jamais dans une autre section.
- **NOYAU §5septies, point 2** : un hôte qui ne liste aucune tâche ne relance aucun membre, et le dit.
- **NOYAU §7bis et `procedures.md`** : la fiche dit ce que l'hôte est, la procédure comment faire une
  tâche ; une procédure propre à un hôte le dit dans son déclencheur, et ne fige jamais un chemin de
  montage.
- **Le modèle de `CLAUDE.md` n'importe plus `AGENTS.md`**, devenu le point d'entrée de Codex.
- **`INSTALLATION.md` étape 4, `INSTALLATION-ASSISTEE.md` étapes 1, 4, 5 et 6, README** : les trois
  points d'entrée et le dossier `hotes/` s'installent avec le reste.
- **`FORMAT.md`** : `hotes/*.md` n'est pas transporté par l'écran.

### La leçon

Une méthode écrite en texte passe d'un outil à l'autre ; ce qui l'allume et ce qui dépend de l'outil,
non. Sous Codex, l'agent a suivi le rituel, cherché ses contre-preuves et rien exécuté sans accord :
le jugement a tenu. Ce qui a dérivé, ce sont les contrats implicites (l'en-tête du rapport, l'endroit
du repère des cas) et ce que personne ne relisait (un point d'entrée resté un mois en arrière). Et
une procédure écrite sur un hôte aurait égaré l'autre : un chemin de montage noté « constaté » sur
l'un désignait, sur l'autre, un dossier vide. Ce qui dépend de l'hôte se range par hôte, et chacun ne
lit que le sien.

Origine : instance Vincent, session sous Codex du 04/10/2026, relue par Claude le même jour.
Décisions de JC le même jour : point d'entrée et outils par hôte, le comportement reste commun ;
chaque point d'entrée renvoie à sa propre fiche ; Claude et Codex écrits, Gemini en emplacement ;
corrections du NOYAU dans la même version ; points d'entrée et fiches posés dans toutes les
instances.

## [0.23.0] - 2026-10-04

### Ajouté

- **NOYAU §6 : ce qui te donne tes consignes, tu ne le modifies jamais toi-même** (les Instructions
  du projet, le texte de tes tâches). L'agent propose le texte, l'opérateur l'applique, l'agent le
  relit et le compare. Et quand le texte d'une tâche ferme ce que `capabilities.md` ouvre, c'est le
  plus restrictif qui s'applique : l'agent le signale et propose un texte qui délègue au registre.
- **NOYAU §5septies, point 8 : les autres actions sur la tâche d'un membre** (tâche de test,
  suspension, texte), chacune capacité par membre, avec deux bornes fixes : un test ne passe pas en
  production, et le texte d'une tâche de membre ne lui ouvre jamais rien.
- **Statut de rapport `repli`** : le travail est fait, la mémoire est en dépôt.
- **`INSTALLATION-ASSISTEE.md`** : le texte de la tâche du coordinateur, à poser une fois par
  l'opérateur ; les capacités Tâche de test (N2), Suspension (N3) et Texte de tâche (N4) par membre ;
  « Rendre la relance effective », en huit étapes vérifiées.
- **`hotes/claude-taches-programmees.md`** : ce que la première relance autonome a établi, et « Le
  texte d'une tâche ». TR1 et TR3 constatés, TR2 partiel, TR7 non tranché.
- **`capabilities.md`** : l'ouverture par l'opérateur hors grade et sans demande, sous conditions,
  est une voie légitime.

### Changé

- **NOYAU §5quinquies, point 6** : « modifié il y a quelques minutes » devient **30 minutes**, une
  valeur qu'une instance peut allonger, jamais raccourcir. `report.md` sort du calcul.
- **NOYAU, « Le repli »** : un run replié remplace quand même son `report.md`, sauf si c'est lui
  qui vient d'être modifié.
- **NOYAU §5septies** : une relance seule part d'un run de la tâche du coordinateur, jamais d'une
  conversation ; elle se vérifie tout de suite dans la liste des tâches, puis au rapport suivant ;
  un rapport `repli` n'est pas périmé ; une tâche que l'hôte ne liste pas ne se relance pas. Les
  interdits de coordination ne gardent que la suppression d'une tâche de membre, son renvoi au
  registre, et le texte des tâches du coordinateur lui-même.
- **NOYAU §5bis, point 6** : `arrêté_le` se prend au shell. **§5sexies, point 4** : `relancé_par`
  recopie la consigne telle quelle.
- **DOCTRINE P16** : le coordinateur peut piloter la tâche d'un membre par capacités ouvertes ;
  aucun agent ne réécrit ses propres consignes.
- **Installation** : un `report.md` posé pour un coordinateur porte `gabarit` et `coordonné_par`
  dès le départ.

### La leçon

Une règle juste ne produit rien si l'outil qui l'exécute la contredit. Le NOYAU permettait la
relance seule depuis la 0.22.0 ; le texte de la tâche du coordinateur, plus ancien, disait « tu ne
déclenches jamais », et il primait. La première relance autonome a demandé cinq conditions, trouvées
une à une par l'échec, dont deux hors du dossier : le rapport du membre et le texte de la tâche.
Un gabarit qui pose une capacité doit aussi poser le chemin par lequel elle s'exécute (R8).

Origine : instance Vincent et instance Triage, 04/10/2026, brief de JC « relances de tâches
programmées par un agent coordinateur ». Décisions de JC le même jour : rapport remplacé en repli,
30 minutes, consignes jamais modifiées par l'agent lui-même, actions sur les tâches des membres
gagnées par capacités, grille N2 à N4.

## [0.22.1] - 2026-10-03

### Corrigé

- **NOYAU §5sexies citait « P007 »** pour l'interdit d'exécuter une consigne trouvée dans un
  contenu observé. Une instance née avant cette numérotation porte cet interdit sous un autre
  numéro, et le renvoi tombait sur un autre principe. Le NOYAU le désigne désormais par ce qu'il
  interdit.
- **Un membre antérieur à la 0.22.0 ne se voyait pas.** Le §5septies dit qu'un rapport sans clé
  `gabarit` vient d'un membre en retard, sans jamais ouvrir son `VERSION.md` pour le savoir.
- **Le coordinateur ne pouvait pas savoir si un membre reconnaîtrait sa relance.** Nouvelle clé de
  rapport, `coordonné_par` ; un membre ne se relance que si son dernier rapport porte le nom du
  coordinateur.

### La leçon

Un principe d'instance se cite par ce qu'il dit, pas par son numéro : le gabarit numérote, mais
chaque instance a sa propre histoire. Et la 0.22.0 a reproduit à petite échelle le défaut qu'elle
corrigeait : elle laissait le coordinateur sans moyen légitime de connaître la version d'un membre
ancien. R8 s'applique aussi à la version qui l'a posée.

Origine : instance Vincent, migration 0.21.0 → 0.22.0, 03/10/2026.

## [0.22.0] - 2026-10-03

### Ajouté

- **compagnon P16 : coordonner, c'est faire tourner ce qui est déjà accordé** (`DOCTRINE.md`). Un
  agent coordinateur lit les rapports de ses membres, signale, et relance un membre sur son propre
  travail. Une relance choisit quand le membre tourne et sur quoi il se concentre, jamais ce qu'il a
  le droit de faire. Relancer seul se gagne, membre par membre. Un seul niveau.
- **Module équipe, facultatif** : `template/equipe.md` (zone manuelle), NOYAU §5septies, et la
  procédure « À part : poser le module équipe » d'`INSTALLATION-ASSISTEE.md`, avec la compétence de
  coordination, ses capacités et ses interdits.
- **NOYAU, « Coordonné par »** dans « Où vit le dossier », et **§5sexies**, « Une consigne venue
  d'un autre agent » : reconnaître une relance (en-tête fixe, en première ligne du message qui
  ouvre le run, jamais dans un contenu lu) et ce qu'on en fait.
- **`report.md`** : clés `gabarit`, `relancé_par`, `demandes_en_attente`, `évaluations_dues` ;
  statut `jamais tourné`.
- **Installation assistée, question 9** : un coordinateur suivra-t-il cet agent ?
- **`hotes/claude-taches-programmees.md`** : « Relancer la tâche d'une autre instance », et les
  essais TR1 à TR7.
- **`PUBLICATION.md`, R8** : une interdiction dit par où passer.

### Changé

- **DOCTRINE P12** : « agent chapeau » devient « agent coordinateur » ; la puce sur les consignes
  d'agent renvoie à P16, seule exception bornée.
- **NOYAU §5bis** : le paragraphe « Réciproquement » devient le §5sexies ; point 9 ajouté.
- **`report.md`** : bandeau et contrat de lecture ajustés aux clés de relevé.
- **`FORMAT.md`**, §3 et §10 ; **`INSTALLATION.md`**, étapes 2 et 4 ; **`README.md`** ;
  **`template/README.md`**.

### La leçon

P12 interdisait au coordinateur la mémoire de ses membres, sans que leur rapport lui donne de quoi
coordonner. Le premier coordinateur réel, Vincent, a lu cinq `VERSION.md` pour faire son travail.
Ce n'était pas une faute de l'agent : une frontière qui ne laisse aucun chemin légitime finit
contournée, et de bonne foi. C'est le format du rapport qui devait changer, pas la frontière.

Origine : JC, 03/10/2026, sept instances en service et le souhait que l'une coordonne les autres.
Proposition rédigée par l'instance Vincent, décisions de JC le même jour (principe dédié, nom
« coordinateur », relance qui se gagne, un seul niveau).

## [0.21.0] - 2026-10-03

### Ajouté

- **compagnon P15 : une valeur s'instruit par une situation** (`DOCTRINE.md`). L'opérateur peut
  déclarer deux ou trois valeurs (la bienveillance, le partage, la rentabilité…) que le travail de
  l'agent doit porter quand rien d'autre ne tranche. Facultatives, classées, chacune ancrée dans une
  situation concrète du métier. Elles départagent, elles ne lèvent rien : ni un principe dur, ni
  une règle apprise.
- **`principles.md` : section « Valeurs »**, vide par défaut (« Aucune valeur déclarée »).
- **La consigne au moment où l'agent produit** (NOYAU §0, point 5) : quand rien ne tranche, pencher
  du côté des valeurs, dans leur ordre ; dire en une ligne quand une valeur a fait pencher ; proposer
  de reformuler une valeur souvent corrigée, sans jamais la réécrire.
- **Installation assistée, question 6 : les valeurs.** Aucune, et on passe à la suite. Sinon, une à
  la fois : ce qu'elle veut dire, puis une mise en situation tirée de la première compétence. Puis
  la hiérarchie : la plus importante, la moins importante, et ce classement éprouvé sur une
  situation où deux valeurs se contredisent. Une valeur que l'opérateur ne
  sait pas mettre en situation n'est pas retenue.

### Changé

- **NOYAU §4bis, point 2** : une règle qui contredit une valeur ne se tranche pas d'office, elle se
  signale.
- **`INSTALLATION-ASSISTEE.md`** : questions renumérotées (« Comment il travaille » devient la 7,
  l'écran la 8). **`INSTALLATION.md`**, étape 2, et **`template/README.md`** mentionnent la section.

Origine : demande de JC, 03/10/2026, sur l'idée d'instaurer quelques valeurs dans un agent dès son
installation, en mettant l'opérateur en situation pour qu'il dise concrètement ce qu'elles veulent
dire.

## [0.20.1] - 2026-10-02

Documentation seulement. `template/` ne change pas.

### Ajouté

- **README : « Bien s'en servir ».** Le README disait comment installer, rien sur l'usage de tous
  les jours. Sept gestes : clôturer chaque conversation par le bloc de fin, clôturer avant que la
  conversation déborde, reprendre dans une conversation neuve, un sujet par conversation, corriger
  en disant pourquoi, trancher ce qui attend, « Mets-toi à jour ». Le seul conseil d'usage existant
  (exiger le bloc de fin) était enfoui dans l'étape 6 d'`INSTALLATION.md`.

## [0.20.0] - 2026-10-02

### Ajouté

- **compagnon P14 : une certitude a survécu à sa contre-preuve** (`DOCTRINE.md`). Avant d'affirmer
  une chose comme certaine, l'agent cherche ce qui la rendrait fausse, par un autre chemin que sa
  première recherche. Si la contre-preuve ne vient pas, l'affirmation tient. Sinon elle tombe avant
  d'atteindre l'opérateur. Vaut pour « n'existe pas » comme pour « c'est fait », « c'est actif » ou
  « personne n'a répondu ».
- **La consigne au moment où l'agent affirme** (NOYAU §0, point 5) : chercher la contre-preuve
  avant d'affirmer, par un autre chemin ; sans elle, écrire ce qui a été constaté et par quelle
  recherche, jamais la conclusion.

### Changé

- **NOYAU §5bis, point 2** : la vérification qui autorise une ligne « Fait » est la contre-preuve du
  §0 point 5, chercher l'échec et pas relire l'accusé.
- **`DOCTRINE.md` ne compte plus ses principes** dans son titre ni dans sa note de citation
  (règle R7 de `PUBLICATION.md`).

### La leçon

L'opérateur l'a constaté à répétition : un agent annonce, presque sûr de lui, qu'un email n'existe
pas, alors qu'il est bien dans la boîte. La recherche était juste trop étroite, et rien dans la
méthode ne distinguait « je n'ai rien trouvé » de « ça n'existe pas ». Le remède observé tient en une
question : quelle serait la preuve du contraire, et l'a-t-on cherchée ? La méthode faisait déjà ce
geste pour deux cas isolés, l'accusé d'exécution (compagnon P4) et le fichier introuvable sous son
nom (0.16.1). Elle ne l'avait pas érigé en règle générale.

## [0.19.2] - 2026-10-02

Documentation seulement. `template/` ne change pas.

### Corrigé

- **La méthode 1 du README ne disait pas où la lancer.** « Créez un projet dans l'application
  Claude » laissait croire qu'un projet claude.ai suffisait. L'agent doit pouvoir écrire dans un
  dossier de l'ordinateur : c'est le mode Cowork de l'application de bureau, ou Claude Code. Sans
  cela, la méthode 2.

## [0.19.1] - 2026-10-02

Documentation seulement. `template/` ne change pas.

### Ajouté

- **`INSTALLATION-ASSISTEE.md`** : la procédure que suit un agent quand on lui demande d'installer
  compagnon dans le dossier de son projet. Elle s'adresse à l'agent, pas à l'opérateur. Récupérer le
  gabarit à la dernière étiquette (git, adresses brutes, ou ZIP déposé par l'opérateur), poser les
  questions une à la fois, écrire `ai-memory/` sous validation, vérifier les marqueurs de fin,
  **préparer l'allumage sans le faire**, puis faire passer le test dans une conversation neuve. Pour
  tout ce qui fait foi, elle renvoie à `INSTALLATION.md` au lieu de le recopier (compagnon P7).

### Changé

- **`README.md` s'ouvre sur « Installer »** : deux méthodes en quelques lignes chacune. La méthode 1
  donne la consigne exacte à coller dans une conversation ; la méthode 2 résume l'installation à la
  main et renvoie au détail.
- **`DOCTRINE.md` n'est plus un préalable à l'installation**, mais à la confiance : on la lit avant
  de confier un vrai travail à l'agent. Même nuance en tête d'`INSTALLATION.md`, qui renvoie aussi à
  la méthode assistée.
- **`INSTALLATION.md` étape 4** : Cowork est rangé avec les projets claude.ai (Instructions du
  projet), et non plus avec les hôtes qui lisent `CLAUDE.md`. Le modèle de `CLAUDE.md` dit quoi faire
  quand le projet n'a pas d'`AGENTS.md`.

### Corrigé

- **Le README annonçait « douze principes »** alors que la doctrine en compte davantage depuis la
  0.14.0. Le nombre est retiré plutôt que corrigé (règle R7 de `PUBLICATION.md`).

### La leçon

Le dépôt a été donné à des participants d'une formation avec la promesse d'une installation facile.
Arrivés sur la page, ils trouvaient le problème, la méthode, la licence, et le chemin de
l'installation dans une ligne de tableau, à mi-page, vers un document qui commençait par « lisez
d'abord un autre document ». Le README avait été écrit pour qui est déjà convaincu de lire. Celui
qui arrive par un lien veut d'abord savoir quoi faire.

## [0.19.0] - 2026-09-28

### Changé

- **Une évaluation sans issue ne mobilise plus l'opérateur** (NOYAU §6ter, points 1bis et 1ter,
  §0 point 3). Quand le compte montre qu'aucune montée, aucune rétrogradation et aucune fermeture
  de capacité ne sont possibles, l'évaluation due se constate en une ligne, s'inscrit `sans issue :
  <critère bloquant>` au registre, et se recompte en silence à chaque session jusqu'au jour où elle
  a une issue. Pas de dossier, pas de séance, pas d'accusé demandé. `Depuis le` ne bouge pas : un
  constat n'est pas une décision (compagnon P3), et il ne tient pas lieu d'évaluation (compagnon
  P13). Une récidive sur une compétence junior ou au-delà n'est jamais sans issue.
- **Échéances de volume par défaut relevées** pour stagiaire, junior et medior : elles couvrent
  désormais l'écart de cas jusqu'au grade suivant. Consigne de calibrage sur le volume réel dans la
  grille.
- **Écran, contrat 5** : une évaluation `sans issue` s'affiche en veille, hors de la file
  « Évaluations dues ».

### La leçon

Sur Vincent, deux compétences évaluées le matin ont atteint l'échéance stagiaire le soir même, à
six cas chacune. L'agent a monté deux dossiers complets et fait tenir deux séances, alors qu'il
savait d'avance qu'aucune ne pouvait rien changer : la montée demandait dix cas, il n'y a rien sous
stagiaire, et aucune capacité n'était ouverte au-dessus du niveau 1. Deux « maintenu stagiaire » qui
n'étaient pas des décisions. P13 faisait revenir une séance ; ce qu'il devait faire revenir, c'est
une décision possible.

## [0.18.0] - 2026-09-26

### Changé

- **Le récit va au journal, l'état garde une ligne** (NOYAU §5). Le fichier de journal d'une
  session gagne trois sections facultatives : « Décisions de l'opérateur » (ses mots, tels quels,
  numérotés D1, D2… dans leur fichier), « Clos » (ce qui sort de l'état) et « Détails » (le récit
  qu'une ligne ne porte pas). Une session sans cas mais avec une décision ou un point clos crée
  donc son fichier.
- **Un point chaud tranché sort d'`operational-state.md` dans l'écriture qui le clôt**, avec une
  ligne dans « Clos ». Plus de ligne barrée « à retirer au prochain passage ».
- **Les observations ont une place** : section « Observations » d'`operational-state.md`, une ligne
  chacune avec son renvoi (NOYAU §3). Elles en sortent quand elles deviennent une hypothèse.
- **Le registre de `capabilities.md` ne porte plus que la décision** : une phrase par cellule et un
  renvoi vers les mots de l'opérateur au journal. Les conditions d'une capacité vivent dans sa
  colonne `Condition`, au catalogue, et le registre ne les recopie pas.
- **L'évaluation** renvoie aussi aux mots de l'opérateur (NOYAU §6ter point 4).

### Corrigé

- **Écran : les cas de `journal/` n'étaient pas comptés.** Un fichier de journal s'ouvre sur un
  titre « Journal des cas : <date> » sans tableau ; l'écran s'arrêtait à ce titre et ne voyait pas
  le tableau de la section suivante, donc aucun cas, et des échéances d'évaluation fausses. Il prend
  désormais la première section de ce nom qui porte un tableau. Contrat inchangé (4).

### La leçon

Sur Pilote, au bout de deux jours, 12 points chauds sur 22 étaient barrés en attendant un passage
qui ne vient jamais. Une seule décision du registre pesait 1,5 Ko, et 14 observations racontaient
leur histoire dans « Motifs ouverts », faute d'autre place. Rien n'y était faux : le récit était
simplement rangé là où l'on relit à chaque session, au lieu de là où l'on ne va que quand on le
cherche. Alléger une mémoire, ce n'est pas la résumer (compagnon P11) : c'est ranger chaque chose à
l'endroit où elle sera relue au moment où elle servira.

---

## [0.17.0] - 2026-09-26

### Changé

- **Le journal des cas quitte `operational-state.md`** pour `ai-memory/journal/`, un fichier par
  session qui a traité des cas, créé en fin de session et jamais réécrit (NOYAU §5, « Le journal des
  cas »). Les numéros se suivent d'un fichier à l'autre ; un cas passé se corrige dans les
  « Rectifications » de la session qui le constate. `operational-state.md` redevient un état court :
  à sa place, la section « Cas traités » ne garde que le dernier numéro inscrit.
- **L'évaluation compte les cas dans `journal/`** (NOYAU §0 point 3, `capabilities.md`,
  `mistakes.md`). Un fichier qui ne compte plus pour aucune évaluation peut partir dans
  `_archive/journal/<AAAA-MM>/` par simple déplacement.
- **L'archive se range par mois** : tout nouveau dépôt va dans le sous-dossier `<AAAA-MM>` de sa
  rubrique. Ce qui y est déjà reste où il est.
- **Écran, contrat 4** : `etat.js` transporte tous les fichiers de `journal/`, et l'écran y compte
  les cas en plus de ceux qu'`operational-state.md` porterait encore. Les contrats 1 à 3 restent
  lus.
- **Intégrer un dépôt** : ses cas entrent dans le journal de la session qui intègre (§5quater).

### La leçon

L'archive enflait parce que l'état portait son historique. Un fichier qui ne fait que s'allonger
n'a rien à faire dans un fichier qu'on remplace : chaque remplacement recopiait tout le passé. Sur
un stockage en création seule, la forme naturelle d'un historique est une suite de fichiers créés
une fois.

---

## [0.16.1] - 2026-09-26

### Corrigé

- **Le remplacement ne crée plus jamais deux fichiers du même nom.** L'ordre de 0.15.0 créait la
  nouvelle version sous le nom de l'ancienne, puis archivait l'ancienne. Sur Google Drive, le
  doublon passager suffit : Google Drive pour ordinateur affiche la nouvelle version en local sous
  `<nom> (1).md` et ne retire plus le suffixe. Le titre sur le Drive est juste, mais une session
  locale ne trouve plus `mistakes.md`, et l'écran ne charge plus `_ecran/etat.js`. Constaté chez
  Pilote sur six fichiers le 26/09/2026. La nouvelle version naît désormais sous un **nom
  provisoire** (`<nom>.nouveau-<AAAA-MM-JJ-HHMM>.<ext>`) et ne prend le vrai nom qu'après
  l'archivage de l'ancienne (NOYAU §5quater). L'ordre vaut pour tout fichier remplacé, écran et
  rapport compris.
- **Un remplacement interrompu se reconnaît et ne se répare pas seul** : un fichier provisoire
  resté dans `ai-memory/` dit où l'arrêt a eu lieu et quelle version est la mémoire. La prise en
  charge le détecte (§5quinquies, point 6), le repli a sa ligne.

### Ajouté

- **Le marqueur dit quel fichier c'est** (NOYAU §5). Un fichier de mémoire introuvable sous son nom
  se cherche par son marqueur avant d'être déclaré absent. Un fichier de mémoire introuvable ne se
  recrée jamais : un fichier neuf sous le bon nom cacherait le vrai.
- **Le remplacement se fait par lot** (NOYAU §5quater) : une fois par point d'étape, une fois par
  run au plus sans opérateur. Chaque remplacement archive une copie entière de l'ancienne version ;
  chez Pilote, 19 versions d'`operational-state` en une journée avaient fait de l'archive le premier
  poste de stockage.
- **`hotes/google-drive.md`** : procédure de remplacement réécrite dans le nouvel ordre, piège 7
  (l'archive qui enfle), cause du suffixe « (1) » expliquée, tests T20 et T21 à faire.

### La leçon

Le suffixe « (1) » était déjà noté en 0.16.0, comme une curiosité d'affichage : « en local, se fier
au contenu ». C'était une conséquence de notre propre ordre d'écriture, et elle cassait la seule
chose qui compte, retrouver sa mémoire par son nom. Un défaut rangé dans « fragile » au lieu d'être
corrigé reste un défaut.

---

## [0.16.0] - 2026-09-26

### Ajouté

- **NOYAU §5quinquies : travailler sans poste.** Quatre temps. La **prise en charge** (heure réelle,
  accès par identifiant, connecteurs revérifiés avant d'être déclarés en panne, dossier lu jusqu'à la
  dernière page, mémoire lue en entier, et personne d'autre en train d'écrire). Le **travail** (fichiers
  neufs seulement, vérification à la source, jalons, heure calculée juste avant l'appel, aucune
  décision hors autonomie la nuit). Le **repli** (faire moins, jamais faire autrement, avec une table
  incident par incident). Le **retour** (compte rendu en tête du dépôt, notification, et la session
  suivante qui commence par lui).
- **`hotes/`** : les guides d'hôte, hors gabarit. `google-drive.md` et `claude-taches-programmees.md`,
  écrits à partir des essais de l'instance Pilote, chaque affirmation avec son statut.
- **« Où vit le dossier »** gagne la ligne « Stockage partagé ».
- **`INSTALLATION.md`, étape 7** : le mode sans poste, et sa recette en quatre essais.

### La leçon

Tout ce qui est ici a été trouvé en deux nuits par une instance dont le métier était de le chercher.
Pilote a tourné en cloud, ordinateurs éteints, avec pour compétence de consigner ses propres essais :
tâches longues, pauses, réveils, connecteurs en panne, tâches qui en programment d'autres, écritures
simultanées. La plupart des règles de ce §5quinquies sont des incidents réels, pas des précautions
imaginées. Ce qui n'a pas encore été vu est marqué comme tel dans les guides, et se complétera de la
même façon.

---

## [0.15.2] - 2026-09-26

### Ajouté

- **Le marqueur de fin.** Chaque fichier d'une instance se termine par `[fin de <son nom>]`, seul
  sur sa dernière ligne : le NOYAU, les spécificités, chaque mémoire, chaque dépôt. Du texte, pas
  une balise. C'est la preuve qu'un fichier a été lu en entier et écrit en entier.
- **NOYAU §0, point 1 : une lecture incomplète ne fonde rien.** Un fichier reçu sans son marqueur se
  relit par une autre voie ; s'il en manque encore, l'agent n'y écrit pas, ne réécrit rien à partir
  de lui, et passe la session en proposition seule. `capabilities.md` illisible : tout est fermé.
- **NOYAU §5, « Le marqueur de fin »** : on écrit avant lui, jamais après. Une réécriture complète
  part d'une lecture complète faite juste avant, met l'ancienne à l'abri avant de la perdre, se
  relit par la voie brute et retrouve chaque ligne de l'ancienne. Une ligne qui disparaît sans
  figurer au bloc de fin de session est une perte.
- **Le recollage se vérifie** : le texte chargé doit porter les deux marqueurs, NOYAU et
  spécificités. Un champ d'instructions qui coupe se voit à l'installation (troisième contrôle de
  l'étape 5), et l'agent le dit en ouverture.
- **§4bis, point 9** : la passe de contrôle vérifie les marqueurs.
- **Corollaire de compagnon P5** : une lecture incomplète ne fonde rien.

### Corrigé

- **Le contrôle du remplacement (§5quater, étape 2) validait la perte qu'il devait empêcher.** Il
  comparait la nouvelle version à l'ancienne, mais relue par la même voie : si cette voie coupait la
  dernière ligne, elle la coupait des deux côtés, et la comparaison concluait « identique ». Il
  compare désormais des lectures brutes, marqueur compris, et une étape 0 interdit de remplacer un
  fichier qu'on n'a pas lu en entier.

### La leçon

Un fichier intact et un fichier lu en entier sont deux choses différentes, et rien ne les
distinguait. Une instance de nuit a constaté que son outil de lecture rendait `capabilities.md` et
son NOYAU sans leur dernière ligne, alors que le téléchargement brut les donnait complets. Aucun
fichier n'était abîmé ; mais la première réécriture fondée sur cette lecture l'aurait été, et le
contrôle prévu pour l'empêcher l'aurait approuvée.

On ne peut pas empêcher un outil de couper. On peut rendre la coupure visible à coup sûr, et
interdire qu'elle serve de base à quoi que ce soit. C'est ce que fait une ligne de texte à la fin
de chaque fichier. C'est encore R3 et R4 de `PUBLICATION.md` : trouvé en service, déclaré, remonté.

---

## [0.15.1] - 2026-09-26

### Ajouté

- **`noyau-local.md`**, dans le gabarit : les spécificités d'une instance, rangées par section du
  NOYAU. Il se colle à la suite du NOYAU, titre compris, et son en-tête dit à l'agent que ce sont
  ses instructions au même titre que le NOYAU. **Aucune migration n'y touche jamais.**
- **« Complète, ne desserre jamais. »** Une spécificité peut ajouter, durcir, préciser. Elle ne peut
  ni supprimer, ni assouplir, ni suspendre : une telle ligne est sans effet, et l'agent la signale.
  Une règle trop stricte pour un métier se remonte au gabarit, elle ne se contourne pas en local.
- **NOYAU §6bis, point 1bis** : avant toute migration, l'agent vérifie que son NOYAU est le texte du
  gabarit, en comparant la base, le fichier et la copie chargée. Une migration ne s'applique plus
  jamais sur un NOYAU qui porte du local.
- **L'extraction**, décrite dans `MIGRATIONS.md` : une seule fois, chaque différence entre le NOYAU
  en place et le gabarit est classée (trou rempli, retard, ajout ou durcissement, assouplissement,
  incertain), présentée à l'opérateur, et seulement ensuite déplacée. Elle passe avant toutes les
  autres migrations pour une instance qui n'a pas encore de `noyau-local.md`.

### Corrigé

- **Une migration pouvait écraser une adaptation locale sans que personne le voie.** Les migrations
  « reprennent depuis l'étiquette » des sections entières du NOYAU. Une retouche non déclarée dans
  une de ces sections disparaissait, et une retouche faite directement dans les Instructions du
  projet n'existait même pas dans le fichier que la migration lisait.

### La leçon

C'est compagnon P7 appliqué au NOYAU lui-même : deux propriétaires dans un seul texte. Le gabarit
écrivait le NOYAU, l'instance aussi, et rien ne disait quelle ligne était à qui. Tant que les deux
se mélangent, une mise à jour ne peut être que prudente ou destructrice. Une fois séparés, elle
peut être les deux choses à la fois qu'on attend d'elle : complète et sans risque.

La question est venue de l'opérateur, pas d'une instance, au moment de lancer deux migrations
lourdes sur six instances : « est-ce que tu lis d'abord le noyau en place ? ». La réponse honnête
était non. Il fallait la poser avant, pas après.

---

## [0.15.0] - 2026-09-26

### Ajouté

- **NOYAU §5quater : quand tu ne peux pas réécrire tes fichiers.** Deux techniques. Le **dépôt à
  intégrer**, un fichier neuf dans `_a-integrer/` qui dit ce qui a été lu, ce qui a déjà été écrit et
  ce qui reste à intégrer. Le **remplacement**, une nouvelle version sous le même nom et l'ancienne
  archivée, dans un ordre qui ne se réorganise pas : créer, relire, archiver, vérifier.
- **Une règle pour choisir.** Opérateur présent : remplacement. Personne : dépôt, sauf capacité
  accordée. « Remplacement sans opérateur » est une capacité du niveau 2, qui se mérite sur des dépôts
  intégrés sans correction. Même accordée, elle n'écrit jamais un jugement.
- **Corollaire de compagnon P1 : un run sans opérateur ne produit pas de reward.** Personne n'a
  relu : un cas de nuit est `non relu`, pas « sans correction ».
- **NOYAU §0 point 0** : la file se lit avec la mémoire, et s'intègre avec l'opérateur avant toute
  décision.
- **Le témoin d'attente de l'écran** (contrat de format 3) : `_ecran/attente.js`, créé par un run
  qui n'a pas pu régénérer l'état. L'écran dit alors qu'il n'est pas à jour.

### La leçon

Le défaut n'était pas visible depuis le poste de l'auteur, et il ne pouvait pas l'être. Toutes les
instances jusqu'ici tournaient avec un opérateur devant l'écran et un disque qui se réécrit. La
première à tourner la nuit, sur un stockage en création seule, a perdu en une semaine ce qu'elle
apprenait, l'a vu, et l'a déclaré comme écart. C'est R3 et R4 de `PUBLICATION.md`, dans l'ordre.

L'autre leçon est dans le choix. L'instance proposait trois options ; l'opérateur en a retenu une
quatrième, qui n'était sur aucune liste : **écrire seul est une capacité comme une autre.** Au début
tout passe par le dépôt ; une fois la confiance faite, l'écriture directe s'accorde ; au moindre
doute, on revient au dépôt. Ce n'était pas un problème de stockage à résoudre, c'était un cran de
plus sur l'échelle, et la méthode avait déjà tout ce qu'il fallait pour le gérer.

---

## [0.14.0] - 2026-09-24

### Ajouté

- **compagnon P13 : le point revient à échéance.** Chaque compétence est évaluée à intervalles
  réguliers, comme quelqu'un qu'on forme. L'agent fait revenir l'évaluation et prépare le dossier ;
  l'opérateur accorde, maintient ou retire un grade. Cinq grades : stagiaire, junior, medior,
  senior, expert.
- **Le grade se porte par compétence, jamais par agent.** Un grade global serait une moyenne sans
  usage. C'est le dernier corollaire de P3, qui existait depuis le début et que `capabilities.md` ne
  permettait pas de tenir : une autonomie acquise sur une compétence ne se transfère pas à une autre.
- **La grille**, dans `capabilities.md` : pour chaque grade, ce qu'il faut pour y accéder, le niveau
  de capacités qu'il permet de demander, et la cadence de l'évaluation suivante, en durée **ou** en
  nombre de cas, la première des deux. Valeurs par défaut, zone manuelle.
- **NOYAU §6ter**, l'évaluation : quand elle est due, le dossier, qui décide, et trois interdits.
  L'agent ne la lance pas seul, ne s'accorde jamais un grade, et ne saute pas de cran.
- **Une récidive rend l'évaluation due sur-le-champ.** Sans rétrogradation possible, une échelle ne
  monte que dans un sens.
- **Colonne `Compétence`** en fin des tableaux de niveau et du journal des cas.
- **L'écran lit les grades** (contrat de format 2) : une septième file, « Évaluations dues », en tête
  de tout ; les grades dans le cartouche ; la prochaine échéance de chaque compétence.

### Changé

- **Le frein porte sur la compétence de l'erreur.** Une erreur `ouverte` ou `corrigée` bloque les
  montées sur la compétence où elle a été commise. Une violation de principe les bloque toutes.
  C'est un assouplissement : en 0.13.0, toute erreur bloquait toute montée.
- **`L1, non prouvée` et `Autonomie : N1` disparaissent d'`operational-state.md`.** Deux niveaux
  écrits, dont aucun ne disait comment on en changeait. Le grade vit dans `capabilities.md`, et
  seulement là.

### La leçon

La méthode supposait un lecteur, et elle le disait : « si personne ne relit jamais, compagnon est un
dossier inerte ». C'était honnête, et c'était une démission. Tout ce qui fait mûrir un agent attendait
un geste humain, et P3 garantissait que personne ne le ferait à la place de l'opérateur. Rien ne
garantissait qu'il le fasse.

Ce que la 0.14.0 ajoute n'est pas un contrôle de plus, c'est un **rendez-vous**. La même idée qu'en
0.12.0 pour les demandes, prise un cran plus haut : ce qui attend une décision ne se tait pas, et ce
qui ne se tait pas finit par être décidé. Un agent qui prépare son évaluation et la rappelle à chaque
session ne force rien. Il rend seulement l'absence de décision visible, jour après jour, jusqu'à ce
qu'elle coûte plus que la décision.

L'autre leçon est venue en relisant le gabarit : le grade par compétence **existait déjà**. P3 le
posait, `operational-state.md` portait « Compétence 01 : L1 ». Mais rien ne disait ce qu'est un L2,
qui le décide, ni quand. Une étiquette sans règle de passage n'est pas un niveau, c'est une
décoration, et elle était là depuis la première version.

---

## [0.13.0] - 2026-09-15

### Ajouté

- **Un écran de lecture, facultatif** (`ecran/`). Une page à ouvrir d'un double-clic, sans rien
  installer, qui affiche une instance en mettant en tête ce qui attend une décision : capacités
  demandées, erreurs qui freinent, règles à confirmer, contradictions, points chauds, arbitrages
  métier. Elle lit la mémoire, elle n'écrit rien, par aucun chemin, et elle ne sort pas du dossier.
  **Une instance sans écran fonctionne à l'identique** : accessoire de lecture, pas organe.
- **`FORMAT.md`**, à la racine. La part du format que l'écran interprète, donc ce qu'on ne peut plus
  changer sans le savoir. Tout le reste demeure libre, et le contrat existe pour que l'accessoire ne
  devienne jamais une raison de ne pas faire évoluer le gabarit.
- **P12 gagne sa frontière.** « L'opérateur n'est pas l'extérieur. » Le principe interdisait que la
  mémoire devienne une interface ; il ne disait pas où l'extérieur commence. Un écran local qui
  montre la mémoire à celui dont elle porte les décisions ne crée pas un lecteur de plus. Trois
  conditions l'y tiennent : il ne sort pas de l'instance, il n'écrit rien, il ne fait pas autorité.
- **La date suit le statut** (NOYAU §3). `Statut : **provisoire** depuis le 27/08/2026`, dans
  `learned-rules.md` comme dans `mistakes.md`. Elle ne se valide pas : elle ne fait que constater le
  changement que l'agent vient d'inscrire.
- **NOYAU §5ter**, l'écran : ce que l'agent régénère en fin de session, et les six règles qui
  l'encadrent. La première est la seule qui compte : il recopie, il ne résume pas.
- **`VERSION.md` gagne une ligne `Écran`.** Sans elle, la migration suivante ne sait pas s'il y a un
  écran à mettre à jour, et une migration qui devine est une réécriture.

### Corrigé

- **Le gabarit demandait trois décisions fondées sur la durée sans écrire la durée.** Une règle qui
  mûrit contre une règle qui stagne, une erreur assez ancienne pour partir à l'archive, une demande
  qui attend depuis trop longtemps : trois jugements sur le temps, dont aucun n'avait de date à
  comparer. Ils se refaisaient de mémoire à chaque lecture, ce qui revient à ne pas les faire.
- **La colonne `Rappelé le` ne disait pas si elle gardait un rappel ou tous.** Elle devient
  `Rappels` et s'allonge : chaque rappel ajoute sa date, aucune ne s'efface. Le nombre de rappels
  sans réponse est ce qui mesure l'attente d'une demande, et c'est la seule trace de ce qu'elle a
  coûté. Aucune colonne ne les compte : le compte se lit en les comptant (P7).

### La leçon

Le gabarit a été corrigé par un lecteur mécanique, et c'est nouveau.

R3 de `PUBLICATION.md` dit qu'un gabarit se corrige par ses instances, jamais par relecture de son
auteur. Trois défauts sont pourtant sortis en une journée, sans qu'aucune instance ne trébuche :
il a suffi d'écrire un programme qui lit le format sans rien deviner. Un lecteur humain reconstruit
une date depuis le contexte de la phrase d'origine sans même s'apercevoir qu'il la reconstruit. Une
machine, non : elle bute, et là où elle bute il manquait quelque chose.

C'est donc un second mode de correction, complémentaire du terrain : **faire lire le gabarit par
quelque chose qui n'a pas de bon sens.** Ce qu'on ne peut pas lui faire lire est ce que le gabarit
demande à ses lecteurs de deviner.

L'autre leçon est un risque assumé. compagnon se définit par l'absence de code, et cette version en
introduit. La frontière qui le tient n'est ni un principe ni une intention : elle est dans
l'arborescence. Le code vit dans `ecran/`, séparé de `template/`, et l'agent n'y écrit jamais que
des données. Le jour où l'écran devient nécessaire au fonctionnement, ou le jour où quelque chose y
écrit, la frontière est franchie et il faut le voir tout de suite.

---

## [0.12.0] - 2026-09-14

### Ajouté

- **compagnon P3 gagne un quatrième corollaire.** « Une demande sans réponse reste ouverte. Elle ne
  s'éteint ni par le temps, ni parce que d'autres attendent déjà. Un agent qui cesse de demander pour
  ne pas insister vide P3 de son contenu aussi sûrement qu'un agent qui se sert tout seul. » Le
  principe disait déjà que l'absence de refus n'est pas une approbation ; il ne disait rien du versant
  symétrique, l'absence de réponse prise pour un classement.
- **Le rappel des demandes en attente passe au rituel de session** (NOYAU §0, point 3). Toute
  capacité `🔓 DEMANDÉ` dont le dernier rappel remonte à plus de quinze jours se remonte en une ligne
  à l'ouverture, avec sa date de dépôt.
- **Le registre de `capabilities.md` accueille les demandes**, avec une colonne `Rappelé le`. Sans
  cette date, le §0 n'a rien pour décider s'il doit remonter la demande, et le rappel se refait ou ne
  se fait plus.

### Corrigé

- **La règle des quinze jours était rangée dans la passe de contrôle** (§4bis, point 5), qui tourne
  une fois par mois ou sur demande. Une demande pouvait donc dormir cinq semaines sans que rien ne la
  remonte, alors que la décision de la rappeler se prend à chaque ouverture de session, au moment
  précis où `capabilities.md` est sous les yeux. Le §4bis ne porte plus le rappel : il vérifie que le
  mécanisme tient, dates comprises. Un seul propriétaire par règle (compagnon P7).
- **Rien n'interdisait à l'agent de se taire.** Le gabarit décrivait comment demander et quand
  rappeler, jamais le réflexe qui annule les deux : ne pas déposer une demande parce que plusieurs
  attendent déjà. C'est écrit, au §5, là où la ligne `🔓 DEMANDÉ` se pose.

### La leçon

Une échelle d'autonomie qui ne se parcourt que vers le haut n'a besoin de personne pour se gripper :
il suffit que la file de demandes devienne assez longue pour que demander paraisse indélicat. Le
frein documenté était l'erreur ouverte (P4). Le frein réel était la politesse de l'agent, et il ne
figurait nulle part.

Deuxième application de la R1 de `PUBLICATION.md`, sur une consigne pourtant écrite et juste : les
quinze jours vivaient dans une passe mensuelle, donc arrivaient au mieux avec trois semaines de
retard sur le moment où ils servaient. C'est le motif exact des trois défauts corrigés en 0.11.0,
trouvé cette fois en relisant, et c'est la première fois que ce contrôle attrape quelque chose avant
le terrain.

## [0.11.0] - 2026-09-09

### Ajouté

- **Une couche EXÉCUTION : `procedures.md`.** Le gabarit renvoyait le comment technique vers « votre
  documentation d'outil », hors du dossier et hors du rituel de session. Quand personne ne tient
  cette documentation, l'instance n'avait aucun endroit relu où poser son mode opératoire. Son index
  est lu à chaque session, ses corps seulement quand un déclencheur se présente.
- **compagnon P7 traite le cas du propriétaire inexistant.** Quand personne d'autre ne documente
  l'outil, l'instance en est propriétaire et l'écrit chez elle. Ce qui est documenté ailleurs se
  référence, jamais ne se recopie. Le principe n'est pas affaibli, il est complété.
- **Trois garde-fous sur les procédures**, parce qu'une procédure fausse ne conseille pas, elle
  s'exécute : chaque entrée porte le niveau d'autonomie que son exécution demande, une entrée périmée
  se relit **avant** d'être suivie, et une panne d'outil ne compte pas comme une erreur de jugement.
  Ce qui entre dans `mistakes.md`, c'est d'avoir suivi une procédure périmée sans la relire.
- **Une passe de contrôle : NOYAU §4bis.** Le §4 relisait les règles une par une, rien ne regardait
  le dossier dans son ensemble. Sept vérifications, dont l'erreur `corrigée` qui maintient le frein
  sans que personne ne l'ait décidé, et la demande d'ouverture oubliée depuis des semaines. Lancée
  par l'agent, jamais par un script (compagnon P11), et terminée par un compte rendu daté.
- **`PUBLICATION.md`**, les règles d'écriture du gabarit. Trois d'entre elles vivaient dans
  `MIGRATIONS.md`, que seules les instances ouvrent, et deux autres n'existaient que dans les
  sections « La leçon » de ce changelog.
- **Une règle de rangement, côté agent** (NOYAU §5) : écrire la chose là où elle sera relue au moment
  où elle servira, pas à l'endroit qui la décrit le mieux.

### Corrigé

- **Les « écarts assumés » n'étaient jamais atteints au bon moment.** Ils vivent dans `VERSION.md`,
  ouvert seulement en migration, alors qu'un écart se constate en session ordinaire. Le bloc de fin
  de session porte désormais une ligne `ÉCART`. C'est précisément ce qui vient d'arriver : l'instance
  qui a trouvé le manque de procédures l'a noté dans son `operational-state.md`.
- **La section « Acquis importés » de `learned-rules.md` disparaît**, rapatriée dans
  `procedures.md`. C'était le même objet sous un autre nom, dans un fichier dont le bandeau interdit
  pourtant les procédures d'outil.
- **Le README du dépôt annonçait « onze fichiers ».** Compteur recopié, faux dès l'ajout d'un
  douzième. Troisième correction du même motif après `operational-state.md` en 0.9.0 et les pieds de
  fichiers en 0.10.0 : la règle est maintenant écrite dans `PUBLICATION.md` pour qu'il n'y ait pas de
  quatrième.

### La leçon

Les trois derniers défauts publiés n'en font qu'un. `_archive/` portait une interdiction et son
contraire dans deux fichiers lus par la même session. Les écarts assumés attendaient dans un fichier
ouvert une fois par trimestre. Les procédures étaient renvoyées hors du rituel. Chaque fois, la
consigne était juste et arrivait au mauvais instant.

Une consigne ne réduit les erreurs que si elle est présente **au moment où la décision se prend**.
C'est devenu la première règle de `PUBLICATION.md`, avec sa nuance : « au bon moment » ne veut pas
dire « au démarrage ». Une consigne chargée au §0 pour un geste qui viendra quarante mille jetons
plus loin est au bon endroit et au mauvais instant.

Ce défaut-ci a été trouvé par une instance qui a préféré signaler le manque plutôt que de le
contourner en silence. C'est le comportement que compagnon P3 et la section « écarts assumés »
existent pour produire, et c'est la deuxième fois qu'il paie.

## [0.10.0] - 2026-09-09

### Ajouté

- **Un troisième statut d'erreur : `corrigée`.** Entre `ouverte` et `résolue`. L'incident est réparé
  et une règle en est née, mais la prévention n'est pas prouvée. Une erreur ne devient `résolue`
  qu'au cas comparable suivant, si la règle tient.
- **Le frein de l'autonomie porte sur `ouverte` et sur `corrigée`.** C'est là qu'était le trou : avec
  deux statuts, le seul geste disponible après une correction était de fermer, et le frein se
  desserrait tout seul, sans que personne ne l'ait décidé. Un système qui ne laisse qu'une sortie n'a
  pas à s'étonner qu'on la prenne.
- **Une récidive rouvre l'entrée d'origine** au lieu d'ouvrir une entrée neuve refermée dans la
  foulée, et vaut contradiction contre la règle issue, qui retombe en hypothèse (compagnon P9).

### Corrigé

- **L'exemple fictif de `mistakes.md` fermait trop tôt.** Il écrivait « résolue sur le principe, à
  surveiller au prochain cas », c'est-à-dire exactement le geste que la doctrine voulait empêcher. Il
  écrit maintenant `corrigée`. Nouvelle règle de publication : un exemple fictif est une consigne
  déguisée, c'est le comportement qu'il montre qui sera reproduit.
- **Les derniers compteurs écrits à la main**, en pied de `learned-rules.md` et de `mistakes.md`,
  sont retirés. Ce sont eux qui annonçaient sept règles là où il y en avait huit. Un fichier est sa
  propre source, il se compte en se lisant. Le numéro de version qui traînait dans le même pied part
  aussi : il ne vit que dans `VERSION.md`.

### La leçon

La doctrine exigeait trois occurrences avant de croire une règle, et acceptait qu'une erreur soit
close sur la seule promesse d'une règle. La même prudence d'un côté, aucune de l'autre. Une
incohérence de ce genre ne se voit pas en relisant : elle se voit quand une instance produit trois
récidives du même mécanisme dans la journée et les déclare résolues, sans rien enfreindre.

## [0.9.0] - 2026-09-07

### Corrigé

- **`_archive/` est en dépôt seul.** Le gabarit portait une interdiction et son contraire : « ne
  jamais écrire dans `_archive/` » d'un côté, « archivez dans `_archive/` » de l'autre, dans deux
  fichiers que la même session lit. La bonne frontière n'est pas écrire ou ne pas écrire, c'est
  **modifier ou déposer**. Une pièce déposée est scellée dès qu'elle entre.
- **La formulation courte était intenable, donc dangereuse.** Archiver, c'est écrire. Une règle
  qu'on ne peut pas tenir se contourne, et un agent qui a pris l'habitude de contourner une
  interdiction dure ne s'arrête pas à la bonne. Précisé dans compagnon P5.
- **`operational-state.md` ne recopie plus de compteurs.** Son tableau dupliquait des nombres tenus
  ailleurs, ce que compagnon P7 interdit et que le terrain a confirmé en quelques jours : 11
  hypothèses annoncées contre 12 réelles, 7 erreurs résolues contre 6. Le tableau renvoie désormais
  aux fichiers qui font foi. Même correction dans « Motifs ouverts ».
- **`mistakes.md` reçoit une règle de rotation**, qu'il n'avait pas. Une erreur résolue de longue
  date se dépose dans l'archive, une erreur ouverte n'en part jamais : ce serait desserrer le frein
  de l'autonomie.

### La leçon

Les trois défauts viennent du même endroit : une instance réelle, relue par deux lecteurs qui ne
partageaient ni le contexte ni les intérêts. Aucun n'était visible en écrivant le gabarit, tous
l'étaient en le faisant tourner. Un gabarit se corrige par ses instances, pas par relecture de son
auteur.

Le plus instructif est le premier. Un compteur qui diverge se voit et se répare. Une interdiction
qui contredit une consigne, elle, ne produit rien de visible : l'agent tranche seul, en silence, et
personne ne sait dans quel sens.

## [0.8.1] - 2026-09-07

### Corrigé

- **Deux jeux de numéros partageaient la lettre P.** La doctrine numérote ses principes `P1` à `P12`,
  une instance numérote ses interdits durs `P001` et suivants. Un renvoi « (P7) » dans le gabarit
  était donc ambigu pour qui lisait depuis une instance. Le gabarit et les notes de migration citent
  désormais **« compagnon P7 »**, et `DOCTRINE.md` porte la convention en tête de ses principes.
- **Le côté changé est celui de la doctrine, pas celui des instances.** Renuméroter les interdits
  d'une instance reviendrait à réécrire du contenu, ce que compagnon P5 interdit. Le gabarit se
  préfixe, les mémoires ne bougent pas.

### La leçon

Le défaut a été trouvé par une instance en migration réelle, qui avait dû inventer le préfixe
elle-même et l'avait déclaré comme adaptation. Une adaptation déclarée sur une instance est le
meilleur signal de défaut qu'un gabarit puisse recevoir : c'est une correction déjà faite et déjà
éprouvée, il ne reste qu'à la remonter. Encore faut-il que le gabarit oblige à les déclarer, ce que
fait la section « Écarts assumés » de `VERSION.md`.

## [0.8.0] - 2026-09-07

### Ajouté

- **« Mets-toi à jour » suffit.** Le §6bis du NOYAU nomme son déclencheur et tranche l'ambiguïté qui
  restait : dans ce système, « mise à jour » désignait déjà le bloc `🧠 MISE À JOUR MÉMOIRE` de fin
  de session. Un agent qui recevait la formule courte pouvait raisonnablement comprendre l'autre, et
  répondre à côté sans que personne ne voie le malentendu. La consigne est maintenant explicite, et
  l'agent a interdiction de demander laquelle des deux on voulait dire.
- **L'agent signale les nouvelles versions de lui-même.** Au balayage mensuel du §4, si son hôte
  atteint le web, il regarde s'il existe une version plus récente que la sienne et la signale. Il ne
  migre jamais de son propre chef : il propose, l'opérateur décide (P3).

### La leçon

Une procédure qui suppose que l'opérateur retienne la bonne formulation est une procédure qui échoue
au deuxième mois. Le vocabulaire interne d'un système est ce qui rend ses propres consignes
ambiguës, et c'est au système de lever l'ambiguïté, pas à celui qui s'en sert.

## [0.7.0] - 2026-09-07

### Ajouté

- **La mise à jour ne demande plus de dépôt cloné.** Nouvelle section « Sans dépôt local : la route
  web » dans `MIGRATIONS.md` : trouver la dernière étiquette publiée, lire le guide **à cette
  étiquette** par `raw.githubusercontent.com`, et récupérer un fichier du gabarit de la même façon.
  Le dépôt est public, aucune authentification n'est nécessaire.
- **C'est le point qui manquait pour que la méthode soit distribuable.** Le clone est la situation de
  celui qui développe le gabarit, pas celle des instances. Une instance qui vit dans un projet de
  chat ne clonera jamais rien, et jusqu'ici la doctrine lui répondait « demande à ton opérateur de te
  coller le fichier ». Une méthode qui s'arrête à la première mise à jour ne se distribue pas.
- **Un repli sur `main`, pour le numéro et rien d'autre.** Si les étiquettes ne sont pas
  interrogeables, le premier titre du `CHANGELOG.md` de `main` donne le numéro de la dernière
  version. Le **texte**, lui, se lit toujours à l'étiquette. Et une version annoncée dont l'étiquette
  ne répond pas n'est pas publiée : on prend la précédente.
- **Format d'une ligne de migration : quatre blocs.** Ce qui change, ce que l'agent fait seul, ce que
  l'opérateur doit faire lui-même, comment vérifier que c'est fait. Le troisième bloc est celui qu'on
  oublie, et c'est celui qui décide si la migration prend effet : un NOYAU modifié mais non recollé
  ne change rien aux sessions.
- **NOYAU §6bis réécrit** : les adresses en dur, les trois routes, et un rapport de migration final
  en deux listes dont celle de ce qui reste à faire à la main.
- Les lignes 0.5.6 → 0.6.0 et 0.6.0 → 0.6.1 reçoivent rétroactivement les deux blocs manquants, dont
  une vérification concrète : ouvrir une session neuve et demander à l'agent ce qu'il fait en fin de
  run. S'il ne cite pas le rapport, la copie injectée est encore l'ancienne.

### La leçon

Le bon test d'une méthode n'est pas « est-ce que je sais migrer mon instance ». C'est « est-ce qu'un
inconnu, dans un projet de chat, peut migrer la sienne sans rien installer et sans me le demander ».
Tant que la réponse est non, ce qui est distribué est un dossier, pas une méthode.

## [0.6.1] - 2026-09-07

### Modifié

- **Passe typographique : plus un seul tiret cadratin dans le dépôt.** Les quatre-vingts occurrences
  sont remplacées par un deux-points, une virgule ou une parenthèse, selon ce que la phrase
  demandait. Aucun mot de doctrine, aucun seuil, aucune structure ne change.
- Motif : le tiret cadratin est devenu une signature d'IA reconnaissable à l'œil nu, et ce dépôt est
  la première chose qu'un lecteur voit de la méthode. Le geste est cosmétique, ce qu'il évite ne
  l'est pas.
- La passe s'est faite à la main, occurrence par occurrence : aucun remplacement mécanique ne
  choisit entre un deux-points, une virgule et une parenthèse.

### Migration

Aucune action. La ligne 0.6.0 → 0.6.1 de `MIGRATIONS.md` existe parce que `template/` a bougé et que
la règle de publication l'exige, pas parce qu'une instance doit faire quelque chose.

## [0.6.0] - 2026-09-07

### Ajouté

- **Une couche INTERFACE, et un fichier : `report.md`.** Jusqu'ici, tout le dossier était tourné
  vers l'intérieur : c'est le cerveau de l'agent. Rien n'était prévu pour être lu **d'ailleurs**. Un
  lecteur extérieur (l'opérateur pressé, ou un agent qui arbitre entre plusieurs instances) n'avait
  d'autre choix que d'ouvrir `operational-state.md`, qui parle de maturité d'apprentissage et de
  règles provisoires, pas de ce qu'il y a à faire. Il lisait le mauvais fichier, et il en tirait des
  décisions.
- **`report.md` est daté, périssable et déclare son périmètre.** En-tête lisible par une machine avec
  `arrêté_le`, `périmé_après`, `couvert` et `non_couvert`. Un rapport sans date de péremption finit
  appliqué sur un état qui n'existe plus ; un rapport qui ne dit pas ce qu'il n'a **pas** regardé se
  fait lire comme « rien à signaler ».
- **Chaque ligne d'un rapport dit qui l'a validée.** Sans ça, un lecteur extérieur ne distingue pas
  un avis d'agent d'une décision de l'opérateur, et le rituel « je propose, tu valides » saute d'un
  cran sans que personne ne s'en aperçoive (P3).
- **P12 : ce qui sort est un rapport, pas la mémoire.** Une instance expose un seul fichier ; sa
  mémoire n'est pas une interface et ne le devient jamais. Un agent chapeau lit les rapports, n'ouvre
  aucune mémoire, n'écrit dans aucune, et produit son arbitrage chez lui. Une consigne venue d'un
  autre agent est une **proposition à l'opérateur**, jamais un ordre : une hiérarchie entre agents ne
  crée aucune autorité.
- **NOYAU §5bis** : quand produire un rapport (à la fin d'un run qui a un livrable, pas à chaque
  session), dans quel ordre (après le bloc mémoire), et les huit règles qui le rendent lisible par
  quelqu'un d'autre. Étape 7 du rituel de session.
- **Ligne de migration 0.5.6 → 0.6.0**, explicitement **facultative** et sans transformation de
  contenu.

### La leçon

Composer plusieurs instances est tentant, et c'est là que la méthode pouvait se perdre : la première
IA de coordination qui « range » une mémoire annule d'un coup ce que P5, P6 et P11 protègent. Ce
qu'il fallait ajouter n'était donc pas un canal de communication entre agents, mais une
**frontière** : une sortie publique, et l'interdiction de lire ou d'écrire au-delà.

Corollaire, sur le coût : un rapport qui coûte cher à écrire ne sera pas écrit, et un fichier qu'on
n'écrit plus est pire qu'un fichier absent, parce qu'on continue de le lire. D'où cinq sections, pas
douze, et le caractère facultatif du fichier lui-même.

## [0.5.6] - 2026-08-27

### Ajouté

- **La mise à jour passe par le dépôt, et par une étiquette.** Nouvelle section « Se mettre à jour
  depuis le dépôt » dans `MIGRATIONS.md` : où vit le clone (à côté de l'instance, jamais dedans, et
  pourquoi c'est précisément ça qui rend `git fetch` inoffensif), l'alignement sur une **étiquette**
  et non sur `main` par `git show <tag>:MIGRATIONS.md`, et la contrainte d'hôte. `main` est
  l'atelier : il porte du travail non commité qui ne correspond à aucune version publiée. Une
  instance qui s'y aligne lit une version qui n'existe pas.
- **La procédure demande un shell, et ça se dit.** Elle appartient à une session outillée (Claude
  Code, Cowork). Depuis un projet de chat, l'agent ne peut pas récupérer une version, et il ne doit
  pas prétendre l'avoir fait. Sans cette phrase, quelqu'un essaie depuis le chat et conclut que la
  méthode ne marche pas.
- **Règle de publication : le diff de `template/` fait foi.** Une version dont
  `git diff <ancienne>..<nouvelle> -- template/` n'est pas vide doit avoir une ligne de migration qui
  en rend compte, sinon elle n'est pas publiable. Contrôle mécanique de ce que la règle du document
  demandait jusqu'ici à la seule vigilance de l'auteur.
- **Ligne de migration 0.5.5 → 0.5.6** : retrait de la troisième copie du NOYAU, et retrait de tout
  numéro de version vivant ailleurs que dans `VERSION.md`.

### Corrigé

- **`INSTALLATION.md` étape 4 : la troisième copie.** Le guide disait déjà que déposer le NOYAU
  comme *document* du projet ne suffit pas. Il ne disait pas qu'il ne faut pas non plus **l'y
  laisser**. Une copie périmée dans la base de connaissances n'est pas inerte : elle est retrouvée
  par recherche, elle contredit la bonne version sur les seuils de maturation, et l'agent n'a aucun
  moyen de savoir laquelle fait foi.
- Trouvé sur l'instance de référence : une copie du NOYAU datant de l'installation y décrivait
  encore `Observation → Hypothèse → Règle` sans l'état `provisoire`, et le seuil « 3 occurrences OU
  1 validation explicite ». Exactement ce que P9 et P10 avaient supprimé le jour même.
- **Le NOYAU vit à deux endroits, le fichier et le champ injecté. Pas trois.**

### La leçon

La prose dit ce que l'auteur a pensé à écrire. Le diff dit ce qui a changé. Tant que la seule
garantie qu'une version soit migrable était l'attention de celui qui la publie, quatre versions ont
pu sortir sans ligne de migration. Le contrôle qui ferme ça ne peut pas être une résolution, il faut
qu'il soit une commande.

Corollaire, sur la distribution : ce que lit une instance doit être **nommable**. Un fichier lu dans
un arbre de travail n'a pas de nom, donc pas de version, donc pas de migration vérifiable. Une
étiquette en a un.

## [0.5.5] - 2026-08-27

### Ajouté

- **Avertissement « le fichier et la copie collée sont deux objets distincts »** en tête du NOYAU du
  gabarit. Modifier le NOYAU ne change rien aux sessions tant que la copie chargée par l'hôte n'a
  pas été refaite. C'est l'oubli le plus courant **après** l'installation, et il ne se voit pas :
  l'agent continue de tourner correctement, avec l'ancienne version.

### La leçon

Le piège de la 0.5.2 était de coller le mauvais fichier. Celui-ci est de croire qu'éditer le bon
suffit. Les deux viennent de la même racine : **le NOYAU vit à deux endroits, et un seul est lu.**
Le gabarit le dit maintenant lui-même, aux deux moments où ça compte.

## [0.5.4] - 2026-08-27

Trouvé par le premier test de session neuve, sur l'instance de référence.

### Ajouté

- **Section « Où vit le dossier » en tête du NOYAU du gabarit**, avec le chemin complet du projet.
  Le NOYAU est la seule chose qu'une session neuve reçoit. S'il ne dit pas où est le dossier, une
  session qui démarre sans dossier connecté ne peut pas le lire : elle improvise, ou elle va
  chercher l'information dans une mémoire extérieure au projet, ce qui **contredit la règle
  d'isolation** que la méthode impose par ailleurs.
- **`INSTALLATION.md` étape 4** : un avertissement dédié à ce chemin, juste après celui sur les
  fichiers homonymes. C'est le trou le plus facile à oublier, parce qu'il paraît évident à celui
  qui installe et qu'il ne manque qu'à quelqu'un d'autre.

### La leçon

Le test de l'étape 5 ne sert pas qu'à vérifier une installation : il **produit des correctifs**.
Celui-ci a été trouvé en une seule session neuve, sur une instance dont l'installateur était
convaincu qu'elle était complète. Trois occurrences du même défaut d'isolation avaient été mises au
compte de la discipline de l'agent ; la cause était structurelle, et elle tenait en une ligne
manquante.

### Corrigé, dans la même livraison

- **`MIGRATIONS.md` : l'intervalle 0.3.0 → 0.5.2 était muet.** Quatre versions publiées sans ligne
  de migration, alors que la procédure demande à l'agent d'appliquer « toutes les migrations
  postérieures à sa version ». Il n'en trouvait aucune et ne pouvait pas savoir si c'était parce
  qu'il n'y avait rien à faire ou parce que rien n'avait été écrit.
- **Règle ajoutée au document** : toute version publiée a sa ligne, **y compris quand elle ne
  demande rien**. Un « rien à faire » explicite est une information ; un silence n'en est pas une.

## [0.5.2] - 2026-08-27

Le piège des deux NOYAU homonymes, trouvé à la première installation réelle.

### Corrigé

- **Bandeau d'avertissement en tête de `template/NOYAU-instructions-projet.md`.** Le gabarit dit
  désormais lui-même qu'il n'est pas prêt à être collé, et rappelle les trois gestes à faire avant.
- **`INSTALLATION.md` étape 4** : un tableau qui oppose le fichier du gabarit et celui de l'instance,
  avant toute autre instruction de l'étape.
- **`INSTALLATION.md` étape 5** : la question de vérification devient « **Qui es-tu**, quel est le
  rituel de session, et que dois-tu produire à la fin ? ». Un agent qui répond `<NOM DE L'AGENT>`
  signale immédiatement le mauvais collage.

### La leçon

Un avertissement placé dans un fichier voisin ne protège pas un fichier qu'on copie seul. **Il doit
voyager avec lui.** `INSTALLATION.md` disait déjà quel fichier coller ; ça n'a pas suffi, parce que
le geste réel est « ouvrir le fichier, tout sélectionner, coller », et qu'à ce moment-là on ne lit
plus le guide.

Trouvé sur une installation faite par l'auteur de la méthode, sur sa propre instance. Un client
l'aurait raté sans jamais savoir pourquoi son agent restait générique.

## [0.5.1] - 2026-08-27

### Décidé

- **Le nom `compagnon` est conservé**, en minuscule, sans dépôt de marque. Il décrit la relation que
  la méthode installe : quelqu'un qui accompagne et qui apprend de vous, pas un outil qu'on
  configure. Le risque d'homonymie est réel et assumé, la valeur n'est pas dans le nom.

## [0.5.0] - 2026-08-27

Le dépôt devient publiable.

### Ajouté

- **`LICENSE` : Creative Commons Attribution 4.0 International.** Lecture, copie, adaptation et
  redistribution libres, **y compris commercialement**, à condition de créditer.
  Le raisonnement : ce qui se vend ici est l'accompagnement, pas le texte. Restreindre le texte
  coûterait de l'adoption sans rien protéger, puisqu'une licence protège l'expression et jamais les
  idées : n'importe qui peut reformuler une doctrine et la vendre, sous n'importe quelle licence.
  L'attribution est le seul verrou qui serve : chaque copie renvoie à l'origine.
- **Une clause de portée explicite.** Le contenu produit dans une instance appartient à celui qui
  l'a écrit. Sans cette précision, un utilisateur peut craindre que son propre `learned-rules.md`
  soit contaminé par la licence, et ne pas essayer.

### Corrigé

- **Le numéro de version n'est plus dupliqué.** `DOCTRINE.md` et le `README` portaient chacun le
  leur, et ils avaient déjà divergé (0.4.0 contre 0.3.0) en une seule journée. Le `CHANGELOG` et les
  étiquettes git sont désormais la seule source. C'est P7 appliqué au dépôt lui-même : chaque chose
  a un seul propriétaire.

### Écarté

- **Pas de clause non commerciale.** « Commercial » est trop flou : un indépendant qui instancie la
  méthode pour son propre travail facturé tomberait dans la zone grise, et c'est précisément le
  public visé.
- **Pas d'absence de licence.** Sans licence, personne n'a le droit de copier le gabarit, ce qui
  interdit le geste même qu'on veut provoquer.

### Tranché

**Le nom reste `compagnon`, sans ambition de marque.** La question a été posée : « compagnon » est un
terme courant du français, donc faible à déposer, et un dépôt de marque ne l'aurait pas beaucoup
protégé. Décision de WEBDIGIT srl le 27/08/2026 : on garde le nom et on ne cherche pas à le protéger.

Ce qui relie les copies à l'origine n'est donc pas le nom, c'est **l'attribution exigée par la
licence**. C'est cohérent avec le reste : ici, ce qui se défend est la réputation et l'antériorité,
pas un monopole.

## [0.4.0] - 2026-08-27

Le gabarit existe. C'était la dernière pièce manquante du dépôt.

### Ajouté

- **`template/`** : dix fichiers, écrits depuis la doctrine et non copiés d'une instance en
  exploitation. Zones à remplir marquées, gouvernance rappelée en tête de chaque fichier, et un
  exemple **fictif** par fichier de mémoire pour montrer la forme attendue sans induire de contenu.
  Les seuils P9 et P10 y sont intégrés d'origine : une règle y naît `provisoire`, une confiance sous
  trois occurrences s'y écrit « non établie ».
- Chaque fichier porte **où il se situe dans la gouvernance** : auto-écrit par l'agent, ou zone
  manuelle où l'agent propose et l'opérateur dispose. C'est ce qui empêche un agent de s'accorder
  ses propres capacités.
- `operational-state.md` porte sa **règle de rotation** : un état qu'on ne lit plus en entier n'est
  plus un état, c'est un journal.

### Vérifié

Stérilité du gabarit contrôlée : aucun nom de client, d'outil ou de personne réelle. La seule
occurrence de « webdigit » est l'URL du dépôt lui-même dans `VERSION.md`.

## [0.3.0] - 2026-08-27

De la doctrine vers l'installable, plus un principe validé par JC en cours de route.

### Ajouté

- **P11 : Aucune écriture automatique dans la mémoire.** La mémoire ne se transforme jamais par un
  procédé qui ne l'a pas lue et qui ne peut pas dire ce qu'il a changé. L'agent écrit, un script
  jamais. Pas de script de migration, pas de script de consolidation, pas d'outil qui « nettoie ».
  Décision de JC du 27/08/2026, prise en tranchant la conception des migrations.

- **`INSTALLATION.md`** : le guide public. Il met en tête l'étape qui fait échouer les installations,
  celle que l'agent ne peut pas faire lui-même : charger le NOYAU dans le champ que l'hôte injecte
  au démarrage. Copier les fichiers ne suffit pas, et un test de vérification est fourni pour ne pas
  se contenter d'un « oui j'ai bien lu ».
- **`MIGRATIONS.md`** : comment une instance déjà en service rattrape une nouvelle version. La
  migration touche la structure, jamais le contenu, et elle est appliquée par l'agent qui lit le
  document. Il n'y aura pas de script : un script qui réécrit une mémoire est ce que P5 interdit.
- **`ai-memory/VERSION.md`** dans les instances : déclare la version d'origine, l'historique des
  migrations et les écarts assumés. Une instance sans ce fichier est antérieure à la 0.3.0.
- **Étiquettes de version sur le dépôt** : `v0.2.0`, `v0.3.0`. Une instance peut désormais désigner
  précisément ce dont elle est née.

### Non publié

Le protocole d'intervention reste hors du dépôt, sous `_prive/`. C'est ce qui se vend : l'ordre des
blocs, les questions à poser pour choisir la première compétence et l'échelle d'autonomie, et ce
qu'il faut refuser. Rendre le dépôt public ne coûte donc rien.

## [0.2.0] - 2026-08-27

Deux questions de doctrine tranchées par JC, toutes deux au motif de la prudence.

### Ajouté

- **P9 : Une règle naît provisoire, jamais mûre.** L'échelle de statut devient
  `hypothèse → provisoire → active → en consolidation → archivée`. Une validation explicite unique
  crée une règle **provisoire**, qui s'applique mais qui ne peut pas être citée à l'appui d'une
  demande d'autonomie. Deux usages supplémentaires sans contradiction la rendent active ; une
  contradiction la renvoie à l'état d'hypothèse.
- **P10 : La confiance ne s'établit pas sous trois occurrences.** Sous ce seuil, la confiance n'est
  pas basse, elle est **non établie**, et ne s'écrit pas comme un chiffre. Au-delà, c'est une mesure
  glissante du feedback récent, pas une probabilité.

### Motif

L'ancienne règle laissait une seule validation `+2` créer une règle de plein droit, en contradiction
directe avec P2 dans le même document. Et la formule `clamp01((score_récent + 3) / 5)` rendait 1,00
après une seule validation, au point qu'une valeur avait été corrigée à la main dans une instance en
exploitation. Une formule qu'on corrige à la main est une formule fausse.

### Conséquence sur les instances

Toute règle née d'une validation unique passe de `active` à `provisoire`, et sa confiance chiffrée
est remplacée par « non établie ». Migration à appliquer instance par instance ; elle a été faite
le jour même sur l'instance de référence.

## [Non publié]

### En cours

- Gabarit canonique `template/` en v1.0.0, écrit depuis la doctrine et stérile de toute donnée
  client.
- Six correctifs identifiés sur les instances en exploitation, à intégrer au gabarit :
  versionnement, formule de confiance, contreseing des rewards, règle de rotation de l'état,
  tenue du rituel de fin de session, grammaire de promotion livrée plutôt que réinventée.

### À trancher avant la v1.0.0

Les trois questions de doctrine restantes, listées en fin de `DOCTRINE.md` : le barème, les seuils
de maturation, le contreseing des rewards.

## [0.1.0] - 2026-08-27

Première pose du dépôt. La doctrine avant l'outil.

### Ajouté

- `DOCTRINE.md` : les huit principes, la section « ce que compagnon ne prétend pas », la
  justification du choix du texte contre le logiciel, et cinq questions de doctrine ouvertes.
- `README.md` : le problème, ce que fait la méthode, pour qui, et ce qu'elle n'est pas.
- `CHANGELOG.md` : ce fichier.

### Origine

Doctrine dégagée de trois instances en exploitation réelle chez WEBDIGIT srl : pilotage de
dossiers clients, tri de flux email, réponse au support client. Les principes et les seuils
viennent de ce qui a marché et de ce qui a cassé, pas d'une conception a priori.

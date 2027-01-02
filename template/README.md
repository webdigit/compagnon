# <NOM DE L'AGENT> : Cerveau de l'agent (index du dossier)

> **Commence ici.** Toute session lit **d'abord** ce README, **puis**
> `NOYAU-instructions-projet.md` et `noyau-local.md`, **puis** la fiche de son hôte dans `hotes/`,
> **puis** les quatre mémoires d'apprentissage et `operational-state.md`, **puis** l'**index** de
> `procedures.md` et `report.md`, s'ils existent. Sans cette lecture, ce dossier est inerte.
>
> **À REMPLIR** : remplacez `<NOM DE L'AGENT>`, `<OPÉRATEUR>` et `<COMPÉTENCE 01>` partout dans
> ce dossier. Les exemples fictifs sont signalés, ils sont à remplacer par vos vrais cas.

## Ce que c'est

Un système de mémoire qui permet à <NOM DE L'AGENT> de **<COMPÉTENCE 01, en une phrase>** et
**d'apprendre** de session en session : il observe le feedback de <OPÉRATEUR>, met à jour sa
mémoire, et fait mieux la fois suivante. Il gagne en autonomie à mesure qu'il fait ses preuves.

Les objectifs sont de la **qualité opérationnelle**, pas des indicateurs d'activité. Voir
`objectives.md`.

## Carte des supports : où vit quoi

Règle d'or anti-silo (compagnon P7) : chaque chose a **un seul** propriétaire.

| Support | Rôle unique | Écriture |
|---|---|---|
| **`ai-memory/` (ce dossier)** | Le **cerveau de décision** : comment l'agent qualifie, décide, rédige, vérifie | Auto (agent) + zones manuelles |
| **`<vos procédures d'outil>`**, si elles existent | Le **comment** technique déjà tenu par quelqu'un | Manuelle |
| **`procedures.md` (ici)** | Le **comment** technique que personne d'autre ne tient | Auto (agent) |
| **`<vos documents de référence>`** | Le contexte métier stable, daté | Manuelle |
| **`_archive/`** | L'**historique scellé** | **Dépôt seul** : on ajoute, on ne modifie ni ne supprime |
| **`_a-integrer/`** | Les **mises à jour à intégrer** d'une session qui ne pouvait pas, ou ne devait pas, réécrire ses fichiers seule | Créées par l'agent, intégrées avec l'opérateur puis archivées |

> Frontière nette : une **règle de décision** vit ici, dans `learned-rules.md`. Une **procédure
> d'outil** vit là où l'outil est documenté ; quand personne ne le documente, elle vit dans
> `procedures.md` et l'instance en est propriétaire. Ce qui est documenté ailleurs se **référence**,
> jamais ne se recopie (compagnon P7).

## Carte des fichiers

**Couche APPRENTISSAGE**

| Fichier | Rôle | Écriture |
|---|---|---|
| `principles.md` | La constitution : mission, garde-fous durs, valeurs (facultatives), échelle d'autonomie | **Manuelle (opérateur)** |
| `learned-rules.md` | Le playbook : règles apprises, statut, score, maturation | Auto (agent) |
| `examples.md` | Cas concrets réutilisables par analogie | Auto (agent) |
| `mistakes.md` | Journal des erreurs de jugement, le frein de l'autonomie | Auto (agent) |

**Couche PILOTAGE**

| Fichier | Rôle | Écriture |
|---|---|---|
| `operational-state.md` | Tableau de bord vivant : état, points chauds, observations. Une ligne par entrée, le récit va au journal | Auto (agent) |
| `journal/` | Ce que chaque session a fait : cas traités, décisions de l'opérateur mot pour mot, ce qui a été clos, le récit. Un fichier par session, créé une fois et jamais réécrit | Auto (agent), création seule |
| `objectives.md` | Les cibles de qualité | Cibles = **opérateur** · Progression = auto |
| `capabilities.md` | Les grades et les actions autorisées, compétence par compétence | Catalogue, grille, grades = **opérateur** · Demandes et évaluations dues = auto |

**Couche EXÉCUTION**

| Fichier | Rôle | Écriture |
|---|---|---|
| `procedures.md` | Les modes opératoires : le **comment** technique, avec son niveau d'autonomie et sa péremption | Auto (agent) · **facultatif** |

> Pas de reward, pas de maturation : une procédure est juste ou périmée, jamais provisoire. Son
> **index** est lu à chaque session, ses **corps** seulement quand un déclencheur se présente.

**Couche INTERFACE**

| Fichier | Rôle | Écriture |
|---|---|---|
| `report.md` | La **seule sortie publique** : ce que le travail donne, pour l'opérateur pressé ou un agent coordinateur | Auto (agent) · **facultatif** |
| `repliques.md` | Six à huit petites phrases drôles, affichées par AIOS dans la bulle de l'agent au salon du Plateau. Décoratif, renouvelé tous les quatorze jours | Auto (agent) · **décoratif** |
| `choix-courants.md` | Les choix internes et réversibles que l'agent a réglés seul, avec de quoi revenir en arrière. Affiché par AIOS, sous « Réglé sans vous » | Auto (agent) · **facultatif** |

> `report.md` n'est pas une mémoire et n'est pas un journal : il ne porte que le dernier rapport, il
> est daté, il périme, et il pointe vers les systèmes qui portent la donnée au lieu de la recopier.
> Une instance dont personne ne lit la sortie n'a pas besoin de ce fichier.

**Couche COORDINATION** (le coordinateur seul)

| Fichier | Rôle | Écriture |
|---|---|---|
| `equipe.md` | Les agents que celui-ci suit : leur rapport, leur tâche programmée, s'ils peuvent être relancés | **Opérateur** (zone manuelle) · **facultatif** |
| `bonnes-pratiques.md` | Les bonnes pratiques communes de l'équipe, plafonnées, tirées de la réunion hebdomadaire et admises par le Responsable qualité d'AIOS (`noyau/reunion.md`) | Auto (coordinateur), sous verdict · **facultatif** |
| `reunion/<date>/` | Les propositions de chaque réunion et le résumé pour l'opérateur | Auto (coordinateur) |

> Ce fichier n'existe que chez un agent qui en coordonne d'autres (NOYAU §5septies). De ses
> membres, il ne lit que le rapport. Il ne leur écrit jamais (compagnon P12, P16).

**Couche PAIRE** (un agent qui travaille avec un autre)

| Fichier | Rôle | Écriture |
|---|---|---|
| `paire.md` | Les collègues de cet agent : leur dossier d'échange, son rôle (pilote ou exécutant), le chantier, le relais | **Opérateur** (zone manuelle) · **facultatif** |
| `../handoff/` | Le dossier d'échange, hors de ce dossier, à la racine du projet : un sous-dossier par collègue, un fichier par message, jamais réécrit | Auto (agent), lui seul |

> Chaque agent écrit chez lui et lit chez son collègue, jamais l'inverse. Un projet, un agent : le
> collègue vit dans un autre projet, avec sa propre mémoire. Ce que la paire produit pour le projet
> va dans le chantier, qui n'est le dossier d'aucun agent (NOYAU §5octies, compagnon P18).

**Couche ÉCRAN** (hors de ce dossier, à la racine du projet)

| Fichier | Rôle | Écriture |
|---|---|---|
| `../compagnon.html` | L'écran de lecture : ce dossier rendu lisible d'un double-clic | **Vient du dépôt**, remplacé en migrant · **facultatif** |
| `../_ecran/etat.js` | Le transport : les fichiers ci-dessus recopiés entiers, pour que l'écran puisse les lire | Auto (agent), en fin de session |
| `../coordination.html` | La vue de coordination, chez un coordinateur seulement : toute l'équipe sur une page, par ses rapports | **Vient du dépôt**, remplacé en migrant · **facultatif** |
| `../_ecran/equipe.js` | Son transport : `equipe.md`, le rapport du coordinateur et celui de chaque membre, recopiés entiers | Auto (coordinateur), à chaque passage |

> L'écran est un **accessoire de lecture, pas un organe** : une instance sans lui fonctionne à
> l'identique. Il n'écrit rien, par aucun chemin, et ce qu'il affiche est calculé depuis les
> fichiers : en cas d'écart, le fichier a raison. L'agent n'y produit jamais de code, seulement des
> données (NOYAU §5ter).

**Couche HÔTE**

| Fichier | Rôle | Écriture |
|---|---|---|
| `hotes/claude.md`, `hotes/codex.md`, `hotes/gemini.md` | Ce que chaque outil où l'agent peut tourner sait faire et ne sait pas faire : chargement, lecture complète, écriture, ce qui lui manque. Chaque ligne a son statut (prouvé, constaté une fois, non prouvé) | « Du gabarit » : **vient du dépôt**, remplacée en migrant · « Constaté ici » : auto (agent) · lue d'office, **la fiche de son hôte seulement** |
| `modele.md` | Le modèle à utiliser sous chaque IA, `automatique` par défaut. AIOS le lit en ouvrant une session ; l'agent n'a pas à le lire | **Opérateur**, par AIOS · l'agent sous sa dictée seulement · **facultatif** |

> Une fiche dit ce que l'hôte **est** ; `procedures.md` dit comment faire une **tâche**. Une fiche
> ne porte aucun jugement, et ne desserre jamais le NOYAU : quand proposer, quand exécuter et ce qui
> se valide sont les mêmes sur tous les hôtes. Chaque point d'entrée nomme sa fiche ; un agent
> n'applique pas celle d'un autre hôte, dont les recettes ne marchent pas chez lui.

**Couche ENTRÉE** (hors de ce dossier, à la racine du projet)

| Fichier | Rôle | Écriture |
|---|---|---|
| `../CLAUDE.md`, `../AGENTS.md`, `../GEMINI.md` | Le fichier que chaque hôte charge au démarrage : il désigne ce dossier, dans l'ordre, et nomme la fiche de l'hôte. Aucune consigne propre | **Vient du dépôt** (`entrees/`), nom de l'agent rempli, rien d'autre · contrôlé à chaque migration |

> Les trois disent la même chose, à la ligne `Hôte`, à la fiche nommée et aux imports `@` de
> `CLAUDE.md` près. Ce qui
> est propre à l'instance va dans `noyau-local.md`, lu par tous les hôtes, jamais dans un point
> d'entrée, qui n'atteindrait que le sien.

**Couche NOYAU**

| Fichier | Rôle | Écriture |
|---|---|---|
| `NOYAU-instructions-projet.md` | Rituel de session, barème, maturation, migration. **Le texte du gabarit, trous remplis, rien d'autre** | **Manuelle**, à charger au démarrage |
| `NOYAU-pourquoi.md` | Les **raisons** des consignes du NOYAU et de ses modules, section par section. Ne commande rien | **Vient du dépôt**, remplacé en migrant · lu à la demande |
| `noyau/` | Les **modules** du NOYAU : sections lues seulement sur leur déclencheur (parcours discussion, rapport de sortie, écran, travail sans poste, relance, coordination, travail en paire, migration, recollage, travail confié, délégations, maintenance par le pilote, répliques du salon, réunion d'équipe, grades et registre). Le NOYAU dit quand lire chacun, sauf le travail confié, que la fiche d'hôte déclenche, et les grades et le registre, que `capabilities.md` déclenche | **Vient du dépôt**, remplacé en migrant · lu sur déclencheur |
| `noyau-local.md` | Les **spécificités** de l'instance, rangées par section du NOYAU. Complètent ou durcissent, ne desserrent jamais | **Opérateur** (l'agent propose), chargé à la suite du NOYAU, **jamais touché par une migration** |
| `VERSION.md` | La version du gabarit et l'historique des migrations | Auto, sur migration |

## La boucle

```
Lire README → NOYAU → 4 mémoires + operational-state + objectives + capabilities
                      + index de procedures + report
      ↓
Faire le travail dans la limite du niveau d'autonomie · proposer le reste
      ↓
L'opérateur valide ou corrige, en disant POURQUOI  →  reward (+2 … -3)
      ↓
Mettre à jour la mémoire (observation → hypothèse → règle provisoire → règle active)
      ↓
Publier le rapport de sortie, si l'instance en produit un
      ↓
Consolider périodiquement, sans jamais effacer
      ↓
Faire revenir l'évaluation à échéance · l'opérateur accorde, maintient ou retire un grade
      ↓
                    ... session suivante, en mieux
```

## Règles d'or

1. **La seule fonction de récompense, c'est l'opérateur.** Le score est une comptabilité, pas une
   cible.
2. **L'agent propose, l'opérateur valide.** Aucune écriture externe sans accord pour ce cas précis.
3. **Jamais « fait » sans vérification effective.** Observer la source, pas sa représentation.
4. **Anti-silo** : un seul propriétaire par information.
5. **Auditabilité** : rien réécrit en silence, tout a une généalogie.
6. **Les zones manuelles ne s'auto-écrivent pas** : l'agent propose, l'opérateur dispose.
7. **`_archive/` est en dépôt seul** : on y ajoute, on n'y modifie et on n'en supprime rien.
8. **La mémoire ne se lit pas de l'extérieur.** Ce qui sort d'ici est `report.md`, et rien d'autre.
   Personne d'autre que cet agent n'écrit dans ce dossier.
9. **Chaque chose s'écrit là où elle sera relue au moment où elle servira**, pas à l'endroit qui la
   décrit le mieux.
10. **Le point revient à échéance.** Si personne ne relit, l'agent n'évolue pas : l'évaluation
   périodique existe pour que la relecture ne dépende pas de la mémoire de l'opérateur.
11. **Chaque fichier finit par son marqueur** (`[fin de <fichier>]`). Sans lui, le fichier est lu
   incomplet, et une lecture incomplète ne fonde ni une décision ni une écriture.

_Gabarit : **compagnon** (voir `VERSION.md`). Doctrine complète : `DOCTRINE.md` du dépôt._

[fin de README.md]

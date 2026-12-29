# hotes/gemini.md : Ce que Gemini sait faire ici

> **Statut : mémoire AUTO-ÉCRITE**, lue d'office à chaque session sous Gemini (NOYAU, « Ta fiche
> d'hôte »). Ce qu'elle contient est un constat d'outil, jamais une règle de jugement : elle complète
> le NOYAU, elle ne le desserre jamais. Chaque ligne porte un statut : **Prouvé** (constaté en
> service, avec la date et la source), **Constaté une fois**, ou **Non prouvé** (cru ou lu, jamais vu).
>
> **Deux parties, deux propriétaires.** « Du gabarit » vient du dépôt compagnon : une migration la
> remplace, l'agent n'y écrit pas. « Constaté ici » appartient à l'instance : l'agent y ajoute ce
> qu'il constate, une ligne et un statut chacun, et aucune migration n'y touche. Une ligne d'ici qui
> contredit une ligne du gabarit ne la remplace pas : les deux restent, et l'écart se signale à
> l'opérateur pour remonter au dépôt (ligne `ÉCART` du bloc de fin de session).

## Du gabarit

> **Aucune instance n'a encore tourné sous Gemini.** Tout ce qui suit vient de la documentation de
> Google, lue le 27/12/2026, et reste donc « non prouvé ». La première session réelle écrit ce
> qu'elle constate sous « Constaté ici », ligne par ligne, et ces lignes remontent au dépôt.

### Comment je suis chargé

- **L'outil est Antigravity**, dont le CLI s'appelle `agy`. Il remplace Gemini CLI pour les comptes
  gratuits et Google One depuis le 18/06/2026. Non prouvé.
- **`GEMINI.md` à la racine du projet**, lu au démarrage. Non prouvé.
- **`AGENTS.md` peut être chargé aussi**, alors qu'il nomme Codex. La ligne `Hôte` de `GEMINI.md`
  l'emporte : ma fiche est celle-ci, jamais `codex.md`. Non prouvé.
- **L'hôte est l'outil, pas le modèle.** Antigravity peut faire tourner d'autres modèles que ceux de
  Google : la fiche reste celle-ci. Non prouvé.

### Lire un fichier en entier

- Rien de constaté.

### Écrire

- Rien de constaté.

### Ce que cet hôte expose

- **Les connecteurs MCP configurés dans Antigravity.** Ce ne sont pas ceux d'un compte Claude ou de
  Codex : une procédure qui en suppose un vérifie d'abord qu'il est là. Non prouvé.

### Ce que cet hôte n'expose pas

- Rien de constaté.

### Les sous-agents

- **En abordant une tâche longue, demande-toi si un morceau se confie** : une lecture lourde, une
  recherche, un premier jet, une relecture à froid. Si c'est utile et bien délimité, confie-le de
  toi-même, sans le demander.
- **Avant d'en lancer un, lis `noyau/sous-agents.md` en entier.** Il dit ce qui se confie, ce qui ne
  se confie jamais, et comment vérifier ce qui revient. Ce qui suit dit seulement ce que l'outil
  permet.
- **Antigravity a des sous-agents** (commande `/agents`). Non prouvé.
- **Leur modèle, et une lecture seule qui tienne** : non établis. Tant qu'un essai ne l'a pas
  montré, un sous-agent est supposé pouvoir écrire.
- **En tâche programmée** : non prouvé. Le premier run qui en lance un l'écrit sous « Constaté ici ».

### Un geste que l'hôte refuse

Un refus de l'hôte (un outil qui refuse, une erreur d'autorisation, un « Self-Modification »)
s'écrit sous « Constaté ici », une ligne, avec le geste, le contexte (tâche programmée,
conversation, connecteur) et la date.

Un second refus du même geste dans le même contexte : la ligne devient **Désactivé**. Tu
n'essaies plus ce geste dans ce contexte, jusqu'à ce qu'un essai avec l'opérateur présent
montre que l'hôte l'accepte de nouveau. Alors la ligne passe à **Prouvé**, avec la date de
l'essai.

Un refus n'autorise aucun contournement. Le geste manquant se déclare non fait, avec sa raison.

## Constaté ici

_Rien encore._

[fin de gemini.md]

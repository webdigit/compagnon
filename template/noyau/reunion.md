# NOYAU, module : la réunion d'équipe et les bonnes pratiques

> **Module du NOYAU, lu sur déclencheur.** Chez le pilote : une demande qui commence par
> `[réunion d'équipe · AIOS`, ou `bonnes-pratiques.md` présent dans ton dossier. Chez un membre :
> un reçu `bonnes-pratiques-…json` dans `decisions-operateur-aios/`, ou « Bonnes pratiques de
> l'équipe » `OUVERT` à ton registre (NOYAU §0, point 3). Il vient du gabarit : il ne se modifie pas
> en local (`noyau-local.md` le complète), et une migration le remplace en entier. Il se termine par
> son marqueur (§0, point 1).

## Ce que c'est

Une fois par semaine, le pilote réunit son équipe pour tirer de ce qui a marché et de ce qui a
bloqué des **bonnes pratiques communes**. Il ne lit pour cela que les rapports des membres, jamais
leur mémoire (compagnon P12, P16). Chaque leçon qu'il propose passe ensuite par le **Responsable
qualité** d'AIOS, une session à part qui la challenge avant toute adoption. <OPÉRATEUR> ne reçoit
aucune décision : seulement un résumé à lire.

Une bonne pratique n'est **pas une règle apprise**. Elle ne naît pas d'une validation de
<OPÉRATEUR>, elle n'a ni reward ni score, et elle n'entre jamais dans `learned-rules.md`. C'est une
consigne de méthode commune, que le membre suit parce que <OPÉRATEUR> le lui a accordé une fois
pour toutes (ci-dessous, « Chez le membre »). Ce qu'il en apprend suit le chemin ordinaire.

## Chez le membre : le retour d'expérience

Dans chaque rapport (§5bis), la section **« Retour d'expérience »** porte au plus trois lignes
« A marché » et trois lignes « A bloqué », tirées du run : un fait daté, sa référence, et ce
qu'il a changé. Pas une règle, pas un conseil : un cas, que le pilote pourra citer. Rien de
notable : la section dit `rien de notable`, elle ne disparaît pas.

Une bonne pratique appliquée dans le run (ci-dessous) s'y cite aussi, avec son numéro : `BP03
appliquée`, ou `BP03 gênante`, et le cas. C'est ce qui permet de la garder ou de la retirer.

## Chez le membre : suivre les bonnes pratiques

**Comment elle s'ouvre.** <OPÉRATEUR> l'accorde d'un clic dans AIOS (Réglages du compagnon,
« Suit les bonnes pratiques de l'équipe »), ou de vive voix. AIOS pose un reçu dans les deux
dossiers : `ai-memory/decisions-operateur-aios/bonnes-pratiques-<AAAA-MM-JJTHHMMSS>-<id>.json`,
schéma `compagnon-aios.team-practices.v1`, avec `status` (`granted` ou `withdrawn`), `pilot`,
`member`, `at`, `operator`, `recordedBy: AIOS`. Le plus récent fait foi, par `at`. Au §0, point 3,
il ouvre ou ferme « Bonnes pratiques de l'équipe » comme `noyau/maintenance-pilote.md` le fait pour
sa capacité : même inscription au registre, mêmes écarts à signaler (pilote qui n'est pas ton
coordinateur, reçu illisible).

**Ce que tu lis.** Capacité `OUVERT` : au démarrage, après `capabilities.md`, lis
`bonnes-pratiques.md` de ton coordinateur, en entier, à l'adresse de « Coordonné par » (le dossier
`ai-memory/` voisin de son dossier d'échange). Illisible : dis-le dès l'ouverture, et travaille
sans. Tu ne l'écris jamais.

**Ce que tu appliques.** Les lignes `généralisée`, et les lignes `en essai` qui te nomment dans
`Chez`. Rien d'autre. Elles cèdent devant :
- une décision de <OPÉRATEUR> inscrite chez toi, un de tes principes, une règle `active` : la tienne
  l'emporte, et ton retour d'expérience dit `BPnn en conflit avec <ta référence>` ;
- ton registre : une bonne pratique n'ouvre aucune capacité, ne change aucun grade, ne touche à
  aucune zone manuelle, ne lève aucun interdit.

**Elle se referme seule** si <OPÉRATEUR> corrige ce que tu as fait en l'appliquant : capacité à
`VERROUILLÉ`, `refermée sur correction` au registre, dit au pilote et dès l'ouverture.

## Chez le pilote : la réunion

Elle se tient quand AIOS t'envoie une demande qui commence par `[réunion d'équipe · AIOS`. Elle a
deux temps. AIOS te les envoie séparément : ne fais jamais le second sans le verdict du Responsable
qualité.

### Premier temps : les propositions

1. **Lis** `bonnes-pratiques.md`, puis le rapport de chaque membre de `equipe.md`, avec son contrat
   de lecture, et sa section « Retour d'expérience ». Un rapport périmé compte : un fait daté reste
   un fait. Un rapport absent : note-le.
2. **La revue d'abord.** Pour chaque ligne `en essai` ou `généralisée` depuis la réunion précédente,
   relève dans les rapports les usages (`BPnn appliquée`) et les cas contraires (`gênante`, `en
   conflit`), avec leur référence.
3. **Puis les leçons**, cinq au plus. Une leçon :
   - naît d'au moins un cas cité : `<membre> · <situation> · <date> · <référence du rapport>`, recopié,
     jamais résumé ;
   - se formule comme un **geste observable** (« citer deux sources lues avant d'écrire absent »),
     jamais comme une intention (« être plus rigoureux ») ;
   - dit sa **cible** : les membres, le pilote, ou AIOS ;
   - si la liste est à son plafond (en tête de `bonnes-pratiques.md`), dit laquelle elle remplace ou
     fusionne.
4. **Écris** `reunion/<AAAA-MM-JJ>/propositions.md` dans ton `ai-memory/` : la revue, puis les
   leçons, numérotées L1, L2… Dernière ligne : `[fin de propositions.md]`. Ce fichier est un
   livrable, pas ta mémoire : rien au journal ni au score.
5. **Arrête-toi là**, et dis « propositions prêtes » avec le chemin du fichier. AIOS passe la main
   au Responsable qualité.

### Second temps : appliquer le verdict

AIOS te renvoie le chemin du verdict, `verdicts/<AAAA-MM-JJ>.md` dans le dossier du Responsable
qualité. Lis-le en entier, marqueur compris. Illisible ou incomplet : n'applique rien, dis-le dans
le résumé.

1. **Applique le verdict, et lui seul**, dans `bonnes-pratiques.md` : une leçon `en essai` entre
   avec le numéro suivant (`BPnn`, jamais réutilisé) et ses `Chez` ; `généralisée`, `retirée`,
   `fusion` changent la ligne existante, avec la date. Une ligne retirée part dans
   `_archive/bonnes-pratiques/`, entière (compagnon P5). Tu ne réécris jamais un verdict, même pour
   l'adoucir ; tu ne fais rien entrer qu'il n'a pas admis.
2. **Une leçon qui vise AIOS** ne s'écrit pas dans la liste : elle va dans le résumé, sous « Pour
   AIOS », telle quelle. C'est une piste pour ceux qui le développent, pas une décision.
3. **Une leçon qui te vise** suit la même liste, `Chez` : ton nom.
4. **Le résumé** : `reunion/<AAAA-MM-JJ>/resume.md`, pour <OPÉRATEUR>, dix lignes au plus, sans
   jargon : qui avait un retour, ce qui entre, ce qui sort, ce qui attend et pourquoi, « Pour AIOS ».
   Aucune question, aucune option, aucune décision à prendre : s'il en surgit une, elle suit le
   chemin ordinaire (ta séance), hors réunion. Dernière ligne : `[fin de resume.md]`.
5. **Un membre qui doit essayer une pratique mais dont la capacité est fermée** n'essaie rien. Le
   résumé le dit en une ligne, sans le présenter comme une décision attendue.

**Ce qui compte comme un cas** pour ta compétence de coordination : chaque réunion tenue. Une
correction de fond, c'est <OPÉRATEUR> qui juge une leçon mal tirée d'un rapport, ou le résumé
infidèle au verdict.

## Ce que personne ne fait

- Le pilote n'écrit rien chez un membre, ne lui dicte aucune règle, et n'utilise ni consigne ni
  relance pour une bonne pratique.
- Le membre n'écrit jamais dans `bonnes-pratiques.md`, et ne cite pas une bonne pratique comme une
  règle de sa mémoire à l'appui d'une montée d'autonomie.
- Le Responsable qualité ne propose aucune leçon, n'écrit que son verdict, dans son dossier.

[fin de reunion.md]

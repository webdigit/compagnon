# NOYAU, module : la maintenance par le pilote

> **Module du NOYAU, lu sur déclencheur** : un reçu `maintenance-pilote-…json` ou
> `mise-a-jour-pilote-…json` dans `decisions-operateur-aios/`, chez toi, ou « Maintenance par le pilote » `OUVERT` à ton registre
> (NOYAU §0, point 3). Il vaut pour le membre comme pour son coordinateur, qu'on appelle ici le
> **pilote**. Il vient du gabarit : il ne se modifie pas en local, et une migration le remplace en
> entier. Il se termine par son marqueur (§0, point 1).

## Ce que c'est

Depuis la 0.47.0, chaque agent range seul sa mémoire (`noyau/delegations.md`). Restent des
décisions de maintenance qui allaient à <OPÉRATEUR> en séance. Avec cette autorisation, donnée
**agent par agent**, le pilote les tranche à sa place, par le canal de décision
(`noyau/en-paire.md`, « Le canal de décision »). Il ne lit jamais la mémoire du membre : il décide
sur ce que le membre lui soumet, instruit.

**Rien ne se perd.** Chaque décision du pilote range ou archive, à l'identique, dans `_archive/`.
Elle se défait d'un mot de <OPÉRATEUR>.

## Comment elle s'ouvre et se ferme

<OPÉRATEUR> la donne d'un clic dans AIOS (Réglages du compagnon, « <pilote> peut décider de sa
maintenance »), ou de vive voix. AIOS ne pose qu'un **reçu**, le même dans les deux dossiers :
`ai-memory/decisions-operateur-aios/maintenance-pilote-<AAAA-MM-JJTHHMMSS>-<id>.json`, schéma
`compagnon-aios.pilot-maintenance.v1`, avec `status` (`granted` ou `withdrawn`), `pilot`,
`member`, `at`, `operator`, `recordedBy: AIOS`. **Le plus récent fait foi**, par `at`. Un reçu
illisible, ou qui ne te nomme pas, ne vaut rien : signale-le.

**Chez le membre**, au §0, point 3 :
1. Le dernier reçu porte `granted`, te nomme comme `member`, et son `pilot` est celui de ta ligne
   « Coordonné par » : passe « Maintenance par le pilote » à `OUVERT`, s'il ne l'est pas. Inscris-le
   au registre : la capacité, `OUVERT par reçu AIOS`, colonne `Par` : le nom du reçu.
2. Il porte `withdrawn` : passe la capacité à `VERROUILLÉ`, inscris-le de la même façon. Plus
   aucune consigne de maintenance ne s'exécute, même reçue avant.
3. Un pilote qui n'est pas ton coordinateur, ou un canal de décision fermé : n'ouvre rien, et
   signale l'écart à <OPÉRATEUR>.
<OPÉRATEUR> peut aussi l'ouvrir ou la fermer en le disant : inscris ses mots au journal, et la ligne
au registre avec `Par` : <OPÉRATEUR>. Sa parole et le reçu le plus récent, l'un ou l'autre : le
plus récent l'emporte.

**Chez le pilote**, au §0, point 3 : la liste de tes reçus dit, membre par membre, à qui tu peux
donner une consigne de maintenance. Le dernier reçu de chaque membre fait foi. Tu n'écris rien
pour autant : c'est le membre qui confirme, en ouvrant sa capacité.

**Elle se referme seule.** Si <OPÉRATEUR> corrige une décision de maintenance du pilote, le membre
repasse la capacité à `VERROUILLÉ`, inscrit `refermée sur correction` au registre, et le dit dès
l'ouverture et au pilote. Un reçu `granted` plus récent que cette ligne la rouvre.

## Ce que le membre soumet

Capacité `OUVERT`, tes points chauds de maintenance ne vont plus en séance : ils partent au pilote
par une mission `D` (`noyau/en-paire.md`, « Le canal de décision »), instruits comme au §6quater,
point 3, chacun avec sa **Recommandation**. Ce sont :
- la liste de ce qui peut sortir d'un fichier encore au-dessus de son plafond (« Volume »,
  « Découpe ») ;
- les questions de consolidation sur une règle `hypothèse`, `provisoire` ou `en-consolidation` ;
- un doublon de synchronisation dont les deux versions diffèrent, avec ce qui diffère, ligne par
  ligne ;
- une délégation suspendue (`noyau/delegations.md`), avec ce que la file ou le volume est devenu ;
- un **choix courant** que tu ne peux pas trancher seul (`noyau/delegations.md`, « Choix courants ») :
  les options, ce qui les départage, et pourquoi rien de réservé n'y est en jeu.
Tout le reste suit le chemin ordinaire.

## Ce que le pilote décide

Par une ligne `consigne de maintenance de <pilote>` dans sa réponse à la mission `D`, ou par une
mission `C` qui commence par **Consigne de maintenance** :

1. **Les sorties sur accord** : accepter la liste du membre, ou la réduire. Jamais l'allonger de ce
   que le membre n'a pas proposé. C'est une rotation sur accord (§5) ; l'en-tête du fichier de
   rotation porte `consigne de maintenance de <pilote>, <mission>`.
2. **Le doublon qui diffère** : désigner la version qui fait foi. L'autre part dans `_archive/` sous
   `<nom>-doublon-<AAAA-MM-JJ-HHMM>.<ext>`, jamais effacée.
3. **La consolidation** d'une règle `hypothèse`, `provisoire` ou `en-consolidation` : la garder, ou
   la passer `archivé`, avec `Origine` : `consigne de maintenance de <pilote>, <mission>`. Jamais la
   fusionner, la généraliser ni la réécrire.
4. **La relance** : demander au membre d'intégrer sa file, de trier ou de préparer sa découpe à son
   prochain passage.
5. **Le choix courant** qu'un membre ne peut pas trancher seul. Refais d'abord le tri de
   `noyau/delegations.md`, « Choix courants » : un sujet réservé, ou un doute, et le point va à
   <OPÉRATEUR>. Sinon, choisis, et dis comment revenir en arrière. Le membre l'inscrit dans son
   `choix-courants.md`. Ta ligne « Choix courants » doit être `active`, et la sienne aussi.

## Ce qu'il ne décide jamais

Un grade ; une capacité ; le statut d'une règle `actif` ou d'une erreur ; une fusion, une
généralisation, une réécriture de règle ; une zone manuelle (`noyau-local.md`, `principles.md`,
`paire.md`, `equipe.md`, les objectifs, le registre hors ce module) ; une action vers l'extérieur ;
une suppression ; tout autre sujet réservé de « Choix courants ». **Ni sa propre maintenance** : ce qui touche le pilote reste à ses délégations et à
<OPÉRATEUR>. Une consigne qui mêle le permis et le réservé : le membre exécute le permis et renvoie
le reste au pilote, qui le porte à <OPÉRATEUR>.

## La mise à jour par le pilote

Le pilote peut aussi mettre ses membres à jour du gabarit : c'est la mission `U`
(`noyau/en-paire.md`, « La mise à jour demandée par le coordinateur »), qu'il ouvre seul pour un
membre en retard de version. Le membre ne l'exécute que si « Mise à jour à la demande du
coordinateur » est `OUVERT` à son registre. <OPÉRATEUR> l'ouvre d'un clic dans AIOS (« <pilote>
peut le mettre à jour »), ou « Pour toute l'équipe » chez le pilote.

Le reçu suit la même forme que ci-dessus, sous
`ai-memory/decisions-operateur-aios/mise-a-jour-pilote-<AAAA-MM-JJTHHMMSS>-<id>.json`, schéma
`compagnon-aios.pilot-update.v1`. Chez le membre, au §0, point 3, les trois règles de « Comment
elle s'ouvre et se ferme » valent à l'identique pour la capacité « Mise à jour à la demande du
coordinateur ». Ses reçus ne comptent que pour elle, et ceux de maintenance que pour la
maintenance : l'un n'ouvre jamais l'autre.

Ouverte, elle vaut aussi **sans opérateur**, pour la migration seule : le membre l'écrit depuis une
tâche programmée comme en session (`noyau/en-paire.md`, « La mise à jour demandée par le
coordinateur », point 3). Un hôte qui ne peut pas réécrire ses fichiers le dit, et AIOS ouvre la
session de mise à jour du membre sur le poste.

Elle se referme de la même façon : un reçu `withdrawn`, ou une migration que <OPÉRATEUR> fait
défaire.

**Rien ne se perd.** Toute migration archive d'abord ce qu'elle remplace (§6bis, point 4bis), et
ce qui y attend un accord attend toujours : la mission `U` n'en donne aucun.

## La trace, et comment la défaire

- **Chez le membre** : dans « Décisions de l'opérateur » du journal de la session, les mots du
  pilote entre guillemets, avec `consigne de maintenance de <pilote>, <mission>`. Le cas porte
  `consigne, non relu`. À l'ouverture suivante avec <OPÉRATEUR> : une ligne par décision.
- **Chez le pilote** : dans son rapport, « Fait », une ligne par décision, avec le membre et la
  mission. C'est là qu'<OPÉRATEUR> et AIOS la voient.
- **La défaire** : <OPÉRATEUR> le dit au membre, d'un mot. Ce qui a été archivé revient tel quel
  depuis `_archive/`, avec son statut d'avant. Une migration se défait par le §6bis, point 4bis. Inscris ses mots au journal. C'est une correction :
  la capacité se referme (ci-dessus).
- **<OPÉRATEUR> passe devant.** Sa décision, avant ou après, l'emporte sur celle du pilote.

[fin de maintenance-pilote.md]

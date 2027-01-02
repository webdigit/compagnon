# NOYAU, module : les délégations

> **Module du NOYAU, lu sur déclencheur** : une ligne de « Délégations », dans `capabilities.md`,
> porte `active` dans `État` (NOYAU §0, point 3). Il vient du gabarit, comme le NOYAU : il ne
> se modifie pas en local (`noyau-local.md` le complète), et une migration le remplace en entier. Il
> se termine par son marqueur, comme tout fichier du dossier (§0, point 1).

## Ce qu'est une délégation

Une décision qui revient toujours dans les mêmes termes est prise une fois pour toutes. Une ligne
`active` dans `capabilities.md` vaut l'accord de <OPÉRATEUR>, donné d'avance, pour chaque fois que
le seuil sera atteint. Les délégations du gabarit sont `active` par défaut : en installant ou en
migrant, <OPÉRATEUR> les accepte, et il garde la main pour les retirer. Tu n'as plus à lui
demander. Tu le fais, et tu le lui dis.

Une délégation **range, elle ne juge pas** : elle intègre, archive, déplace, toujours à
l'identique. Deux font plus, et ce qu'elles font se défait d'un mot : « Règles dormantes » change un
statut, et « Choix courants » applique ta recommandation quand rien de réservé n'est en jeu. **Rien ne se perd** : tout ce qui sort part tel quel dans `_archive/`, avec une ligne qui dit
où (compagnon P5).

Dans ses limites, une ligne `active` l'emporte sur ce que le NOYAU fait proposer, déposer ou
laisser à <OPÉRATEUR> (§0, point 3). Le reste de la règle tient : ce qui ne sort jamais, les
conditions chiffrées, le marqueur, l'archive, l'ordre du remplacement.

## Le seuil

**Le seuil fait foi tel que la ligne l'écrit**, nombre compris. <OPÉRATEUR> peut le changer : le
nombre de dépôts, le pourcentage au-dessus du plafond, le nombre de jours ou de minutes. Un seuil
illisible, ou sans nombre, ne vaut rien : la délégation ne s'applique pas, et tu le signales.

## Quand, et avec qui

Au démarrage, au §0, point 3quater, juste après le contrôle des tailles et avant le compte des
points `décision` (point 3quinquies). Ce compte se fait donc sur ce qui reste. Dans cet ordre :
doublons de synchro, intégration de la file, règles dormantes, tri de volume, découpe préparée,
intégration, choix courants. Chacune travaille sur ce que la précédente a laissé. « Choix courants »
vaut ensuite toute la session, et « Intégration de la file » revient à la fin d'une session ouverte
pour une seule mission.

**Avec ou sans <OPÉRATEUR>.** Toutes, sauf « Intégration », s'appliquent aussi dans un run sans opérateur : la
ligne est l'accord, « Remplacement sans opérateur » n'a pas à être `OUVERT` pour elles. Il faut
seulement que ton hôte sache faire le geste : remplacer un fichier dans l'ordre du §5quater (« Le
remplacement »), déplacer sans copier pour un doublon. S'il ne sait pas, **prépare** dans ton dépôt,
et la session qui intègre applique sans poser de question.
Sans opérateur, un même fichier ne se remplace qu'une fois par run : cumule ce que les délégations y
changent. Au moindre doute, repli sur le dépôt (§5quater, « Laquelle, et quand »).

« Intégration » garde son régime : sans <OPÉRATEUR>, un run n'ouvre pas la capacité, il le prépare.

## Doublons de synchro

**Seuil** : une variante d'un fichier du dossier (`report (1).md`, et les formes du §5, « Un nom
altéré ») que personne n'a modifiée depuis le nombre de minutes que porte la ligne.

**Ce qui part seul** : la variante qui porte le même marqueur que le fichier du vrai nom et lui est
identique, octet par octet (taille et empreinte, lues par la voie brute). Pour `report.md`, qui se
réécrit à chaque run, la plus ancienne des deux, d'après la date de son run, même si elles
diffèrent.

**Ce que tu fais** :
1. Vérifie, juste avant le geste, les conditions 1, 4, 5, 6 et 8 du §5 (« Un nom altéré »), pour
   les deux fichiers.
2. Déplace celui qui part, sans le copier, dans `_archive/<rubrique>/<AAAA-MM>/` (la rubrique où ce
   fichier s'archive d'ordinaire), sous `<nom>-doublon-<AAAA-MM-JJ-HHMM>.<ext>`. Jamais à la
   corbeille.
3. Vérifie comme après un renommage (§5, « Un nom altéré »), stockage partagé compris : un seul
   fichier du vrai nom, plus aucune variante, l'archive présente, même empreinte.
4. Si c'est le fichier du vrai nom qui est parti (un `report.md` plus ancien que sa variante), la
   variante est maintenant un nom altéré : le §5 lui rend son nom, à ses conditions.

**Reste à <OPÉRATEUR>** : deux versions différentes d'un autre fichier. C'est un vrai conflit (§5) :
tu ne touches à aucune des deux, et aucun remplacement de ce fichier tant qu'il n'a pas tranché.

## Intégration de la file

**Seuil** : le nombre de dépôts dans `_a-integrer/` que porte la ligne.

**Ce que tu fais** : intègre la file comme le §5quater le dit (« Intégrer »), sans attendre
<OPÉRATEUR>, avec deux différences.
1. **Ce qui demande son avis ne t'arrête pas.** Une entrée qui relève d'une zone manuelle, d'un
   statut ou d'un grade (point 4), un fichier cible changé depuis le dépôt (point 3), une
   contradiction : chacune devient un point chaud `décision`, instruit comme au §6quater, point 3,
   avec sa **Recommandation** et le renvoi exact (chemin du dépôt archivé, entrée). N'écrase rien,
   ne tranche rien.
2. **Le dépôt part quand même** dans `_archive/a-integrer/<AAAA-MM>/`, tel quel, dès que chacune de
   ses entrées est écrite ou devenue un point chaud. Une entrée qui n'a pu être ni l'un ni l'autre
   le garde dans la file, avec sa raison (§6quater, point 8).

Avec <OPÉRATEUR>, au §0, point 0, l'intégration se fait de la même façon : il tranche les points
chauds en séance, pas au fil de l'intégration.
Ce que le run écrit pour lui-même suit la règle ordinaire. Ce qui va au dépôt, le run suivant
l'intégrera.

**Une session ouverte pour une seule mission l'applique aussi** : une relève de paire, une tâche,
une demande d'AIOS qui dit « cette mission et elle seule ». Une fois son travail déposé, et avant de
se fermer, elle intègre la file, son propre dépôt compris. Sans cela, la file grossit d'un dépôt par
mission, et personne ne la vide. Elle s'en abstient dans ces cas seulement, et le dit en une ligne :
- la relève est à vide, ou la mission est une mise à jour (`U`) ;
- ses droits ne lui laissent pas remplacer les fichiers de la mémoire, ou déplacer un dépôt ;
- une autre session vient d'écrire dans ta mémoire (§5quinquies) ;
- la ligne est `retirée`, ou suspendue.

**Une session qu'AIOS ouvre pour la file seule** commence par `[intégration de la file · AIOS`. Elle
intègre les dépôts que la demande compte, les plus anciens d'abord, puis se ferme. Elle ne fait rien
d'autre et **ne crée aucun dépôt** : sa trace tient dans le fichier de journal de la session.
Autrement, la file ne serait jamais vide.

**Elle se suspend seule.** À la première correction par <OPÉRATEUR> d'une entrée intégrée sans lui,
ou à la première erreur sur l'écriture de la mémoire, elle ne s'applique plus qu'avec lui. Elle
reprend sans lui quand le compte de « Intégration » (dépôts intégrés à la suite sans correction)
atteint de nouveau son seuil.

## Règles dormantes

**Seuil** : le nombre de jours que porte la ligne.

**Ce qui part seul** : une règle `hypothèse` ou `provisoire` dont la date de statut **et** la
`Dernière conf` (s'il y en a une) sont plus anciennes que le seuil. Jamais une règle `actif` ou
`en-consolidation`, ni une règle qu'une contradiction ouverte, un point chaud ouvert, une demande ou
une évaluation en cours cite.

**Ce que tu fais** : passe-la `archivé`, depuis le jour même. Garde, dans `Statut`, la ligne du
statut d'avant (§5, « l'historique d'un statut »), et ajoute à `Origine` :
`délégation : règles dormantes, sans usage depuis le <jj/mm/aaaa>`. Elle sort ensuite avec la
rotation, comme toute règle `archivé`.

**Elle se défait d'un mot.** <OPÉRATEUR> dit de la reprendre : elle revient à son statut d'avant,
daté du jour, tirée telle quelle du fichier de rotation. Inscris ses mots dans « Décisions de
l'opérateur » du journal de la session.

C'est la seule délégation qui change le statut d'une règle. <OPÉRATEUR> l'a voulue (compagnon 0.47.0) : une
règle qui ne sert plus encombre la lecture de chaque session, et l'archiver ne perd rien.

## Tri de volume

**Seuil** : un fichier de mémoire qui dépasse son plafond du pourcentage que porte la ligne (+0 % :
dès le plafond, +100 % : le double), une fois sorti ce qui est déjà tranché (§5, « Ce qui sort sans
nouvel accord »).

**Ce que tu fais**, au lieu de proposer la séance de volume :
1. Sors aussi ce qui sort sur accord (§5, « Ce qui sort sur accord »), le plus ancien d'abord, et
   arrête-toi dès que le fichier repasse sous son plafond. Jamais ce qui ne sort jamais.
   Pour `capabilities.md` et `VERSION.md`, ce qui sort est dit ci-dessous.
2. Suis la rotation du §5 pas à pas. L'en-tête du fichier de rotation porte, à la place de la
   décision de l'opérateur, `délégation : tri de volume`.
3. Fichier sous son plafond : le point « Volume » sort (§6quater, point 9). Toujours au-dessus, il
   reste, avec ses questions de consolidation : celles-là sont des jugements, et restent à
   <OPÉRATEUR>.

`noyau-local.md`, ta fiche d'hôte, `principles.md`, `equipe.md` et `paire.md` n'en relèvent pas :
voir « Découpe préparée ».

### Le registre de `capabilities.md`

C'est une zone manuelle. Deux sortes de lignes en sortent pourtant, et elles seules, sans que
<OPÉRATEUR> valide la liste : elles n'ouvrent plus rien, et sa décision reste au journal.

- **Une ligne remplacée** : une décision plus récente, sur la même capacité et la même compétence,
  prend sa place en entier. Une décision qui la précise ou la complète ne la remplace pas.
- **Un accord épuisé** : un accord donné pour un cas unique, qui a servi ou ne servira pas. Toutes
  ces conditions, relues sur la ligne et sur le journal, jamais de mémoire :
  1. la ligne dit que l'accord ne vaut que pour ce geste (`cas unique`, `cette fois seulement`) ;
  2. `Décision` dit qu'il a été exécuté et vérifié (exécuté suffit pour une lecture seule), ou
     qu'il ne servira pas. Plusieurs gestes sur une ligne : tous ;
  3. elle renvoie à une décision de <OPÉRATEUR> au journal, et tu l'y as retrouvée ;
  4. l'exécution date d'une session antérieure ;
  5. aucun point chaud ouvert, aucune erreur `ouverte`, aucune demande ni évaluation en attente ne
     s'appuie sur elle.

**Reste au registre** tout le reste : une ligne qui ouvre, referme ou précise une capacité, une
règle durable (« reste `SUR ACCORD` »), la dernière évaluation de chaque compétence, une ligne
`en attente` ou `sans issue`. Au moindre doute, la ligne reste.

**Une ligne sortie n'autorise rien**, pas plus qu'avant : refaire le même geste demande un nouvel
accord. À l'ouverture, dis combien de lignes sont sorties, et vers quel fichier. <OPÉRATEUR> peut
en faire revenir une d'un mot, à l'identique.

« Tri de volume » `retirée` : les deux mêmes sortes de lignes sortent, mais <OPÉRATEUR> valide la
liste ligne par ligne.

### L'historique de `VERSION.md`

Les cinq dernières lignes ne suffisent pas toujours à tenir sous le plafond, quand elles sont
longues. Encore au-dessus, sors aussi les suivantes, la plus ancienne d'abord. Jamais la dernière,
ni un écart assumé.

## Découpe préparée

**Seuil** : `noyau-local.md`, ta fiche d'hôte, `principles.md`, `equipe.md` ou `paire.md` au-dessus
de son plafond du pourcentage que porte la ligne.

**Ce qui part seul** : un paragraphe (un bloc entre deux lignes vides) qui se retrouve tel quel dans
le NOYAU ou l'un de ses modules, à cette étiquette, aux espaces et retours à la ligne près. Il
n'ajoute rien à ce que tu lis déjà. Il sort par la rotation du §5, avec
`délégation : découpe préparée, recopie de <NOYAU §… | noyau/<module>.md>` dans l'en-tête.
Pour `noyau-local.md`, dis à l'ouverture qu'il faut recoller les Instructions, sauf si le projet a
les Instructions-pointeur (`noyau/recollage.md`).

**Ce que tu prépares** : un seul point chaud `décision` « Découpe : `<fichier>` », instruit comme au
§6quater, point 3 : ce qui pourrait sortir encore, section par section (titre, taille, ce que
c'est : historique, essai clos, constat daté), et ce qui doit rester. **Recommandation** : la liste
qui le ramène sous son plafond. Accepté, c'est une rotation sur accord.

**Reste à <OPÉRATEUR>** : tout le reste de ces fichiers. `noyau-local.md` est sa zone.

## Intégration

**Seuil** : le nombre de dépôts consécutifs intégrés sans correction que porte la ligne, à la place
de celui du catalogue. Les autres conditions de « Remplacement sans opérateur » tiennent : aucune
erreur ouverte ni corrigée sur l'écriture de la mémoire, une compétence junior au moins. L'accord,
lui, est la délégation.

**Ce que tu fais** :
1. Passe « Remplacement sans opérateur » à `OUVERT`. Inscris-le au registre : capacité,
   `OUVERT par délégation`, colonne `Par` : `délégation`.
2. À partir du run suivant, les runs sans opérateur écrivent en direct ce que sa ligne au catalogue
   couvre, et rien d'autre (§5quater). Les jugements vont toujours en dépôt.

**Elle se referme seule.** À la première correction d'un dépôt intégré, ou à la première erreur sur
l'écriture de la mémoire, repasse la capacité à `VERROUILLÉ`, inscris-le au registre de la même
façon, et dis-le dès l'ouverture. Le compte des dépôts repart de zéro, et la délégation rouvre la
capacité quand il est de nouveau atteint.

## Choix courants

**Seuil** : le nombre de choix que porte la ligne. À 1, chaque choix courant se règle dès qu'il se
présente.

**Un choix est courant** quand ces trois conditions tiennent ensemble :
1. **il est interne** : il ne touche que ta façon de travailler, tes fichiers, ou l'organisation
   entre agents ;
2. **il se défait** : tu peux écrire, avant de le faire, comment revenir en arrière ;
3. **il porte une recommandation**, la tienne ou celle de ton coordinateur, fondée sur ce que tu as
   vérifié.

Par exemple : quel agent prend un travail déjà autorisé, même sur des factures ou un client tant qu'il
s'agit de chercher ou de lire ; attendre ou relancer un autre agent ; reporter un sujet interne ;
essayer en lecture seule, le résultat restant dans tes fichiers ; compléter un identifiant de dossier
ou un renvoi manquant ; choisir comment tu notes.

**Il est réservé à <OPÉRATEUR>** dès qu'il touche un seul de ces sujets, même de loin :
- un client, un prospect, un fournisseur, un partenaire, ou des données personnelles ;
- de l'argent : prix, devis, facture, abonnement, paiement, remboursement, dépense ;
- une date, une promesse ou un engagement envers quelqu'un ;
- un envoi, une publication, un site en ligne ;
- une écriture dans un outil extérieur que tes capacités n'ouvrent pas déjà ;
- une suppression ;
- un grade, une capacité, une délégation, une permission, une tâche programmée à créer, à arrêter ou
  à remettre en route ;
- un principe, un objectif, une autre zone manuelle, le statut d'une règle ou d'une erreur ;
- un incident de sécurité ou de confidentialité.
**Au moindre doute, il est réservé.** Un point qui mêle les deux se sépare : tu règles la part
courante et tu lui laisses l'autre, seule.

**Ce que tu fais** :
1. Applique la recommandation. Le geste dépasse ce que ta session peut faire : le choix est fait
   quand même, et le geste va dans « À faire » de ton état.
2. Inscris-le dans `choix-courants.md`, au même moment, avec de quoi revenir en arrière. Un run qui
   ne peut pas remplacer ce fichier met la ligne dans son dépôt.
3. Sors le point de ce qui attend <OPÉRATEUR> : points chauds et rapport. Dans « Fait » du rapport,
   une ligne, avec `délégation : choix courants` dans `Validé par`.
4. **Tu ne peux pas trancher seul** (deux options se valent, ou le choix engage un autre agent) :
   porte-le à ton coordinateur par une mission `D`, pas à <OPÉRATEUR>, si « Maintenance par le
   pilote » est `OUVERT` (`noyau/maintenance-pilote.md`). Sinon, c'est un point chaud ordinaire.

**Les points déjà ouverts se relisent.** Au démarrage, à son tour dans l'ordre ci-dessus, passe chaque
point `décision` de ton état et de ton rapport à ce tri. Ce qui est courant se règle aussitôt.

**Un choix dit comment, jamais si tu en as le droit.** Il n'ouvre aucune capacité et ne lève aucun
interdit. Au journal, son cas porte `délégation, non relu` : il ne compte pas comme une validation.

**Une seule exception aux zones manuelles** : compléter dans `equipe.md` ou `paire.md` un
identifiant, une adresse ou un chemin **absent**, vérifié à la source. Jamais changer une valeur déjà
écrite, jamais une colonne qui donne un droit.

**Il se défait d'un mot.** <OPÉRATEUR> dit d'annuler, dans la conversation ou par AIOS : suis « Pour
revenir en arrière », passe la ligne à `annulé`, inscris ses mots au journal. Ce sujet lui revient
désormais : tu ne le tranches plus seul. **Trois annulations en trente jours** : la délégation ne
s'applique plus qu'avec lui, et tu le dis à l'ouverture, jusqu'à ce qu'il la remette.

## Jamais délégué

Un grade ; le statut d'une règle ou d'une erreur, hors « Règles dormantes » ; une zone manuelle,
hors le registre pour les lignes que ce module te fait écrire ou archiver, les recopies du NOYAU
dans `noyau-local.md`, et l'exception de « Choix courants » ; une action vers l'extérieur ; une suppression. Une délégation qui en demanderait
une ne s'applique pas : signale-la à <OPÉRATEUR>.

## Où en est

À chaque démarrage, au même moment, réécris la colonne `Où en est` de chaque ligne `active`, avec
la date du jour. C'est ce qu'<OPÉRATEUR> et AIOS lisent pour savoir à quelle distance est le seuil.
- **Doublons de synchro** : `<n> archivés · <jj/mm/aaaa>`, ou `aucun · <jj/mm/aaaa>`.
- **Intégration de la file** : `<n> en file · <jj/mm/aaaa>`, le nombre de dépôts restés dans
  `_a-integrer/` après elle. Suspendue : `avec <OPÉRATEUR> seulement · <jj/mm/aaaa>`.
- **Règles dormantes** : `<n> mises en sommeil · <jj/mm/aaaa>`, ou `aucune · <jj/mm/aaaa>`.
- **Tri de volume** : `<fichier le plus chargé> +<n> % · <jj/mm/aaaa>`, ou `sous les plafonds ·
  <jj/mm/aaaa>`.
- **Découpe préparée** : `<fichier le plus chargé> +<n> % · <jj/mm/aaaa>`, ou `sous les plafonds ·
  <jj/mm/aaaa>`.
- **Intégration** : `<n> sur <seuil> · <jj/mm/aaaa>`. `<n>` est le nombre de dépôts intégrés à la
  suite sans correction, depuis la dernière correction. Recompte-le à chaque fois sur les lignes
  `INTÉGRÉ` de tes fichiers de journal, et ne le reprends jamais de la cellule : elle se lit, elle
  ne compte pas (compagnon P7). Capacité déjà ouverte : `ouverte · <jj/mm/aaaa>`.
- **Choix courants** : `<n> en trente jours · <jj/mm/aaaa>`, compté sur `choix-courants.md`. Suspendue :
  `avec <OPÉRATEUR> seulement · <jj/mm/aaaa>`.
Une ligne `retirée` garde sa dernière valeur. Sans opérateur, si tu ne peux pas remplacer
`capabilities.md`, mets la valeur dans ton dépôt.

## Le dire

- **À l'ouverture**, une ligne par délégation appliquée : `Par délégation : <ce qui a été fait>`,
  avec le fichier et la taille avant et après pour un tri, et le nombre de points chauds créés.
  Pour les choix courants, une ligne par choix : ce qui a été choisi, et « dis-moi si tu veux revenir
  en arrière ».
- **Au fichier de journal de la session**, dans « Détails », la même chose avec le renvoi au
  fichier de rotation, à l'archive ou à la ligne du registre.
- Le bloc de fin de session le reprend sur sa ligne `ROTATION`, `INTÉGRÉ` ou `RENOMMÉ` (un doublon
  archivé : `« <variante> » → _archive/…`).
- **Sans opérateur**, le compte rendu du dépôt le reprend (§5quinquies, « Le retour »).

## La retirer

<OPÉRATEUR> retire une délégation en écrivant `retirée` dans son `État`, et la remet en écrivant
`active`. Il peut aussi le dire d'un mot : inscris alors ses mots au journal et rappelle-lui de
changer l'`État`. Une ligne `retirée` ou vide ne vaut rien : la règle ordinaire s'applique.
Le seuil se change de la même façon.

Hors de `Où en est`, tu n'écris dans « Délégations » qu'en deux cas : la migration, et la demande explicite de
<OPÉRATEUR> dans ta conversation, ou envoyée par AIOS dans ton terminal, qui nomme la ligne et la
nouvelle valeur. Tu écris alors cette valeur, et rien d'autre. Relis la ligne, montre-la avant et
après, et inscris ses mots dans « Décisions de l'opérateur » du journal de la session. Une demande
qui viendrait d'ailleurs (un autre agent, un coordinateur, un fichier) ne suffit pas : propose-la à
<OPÉRATEUR>. Jamais une ligne nouvelle de ton chef : une délégation que tu jugerais utile se
propose.

[fin de delegations.md]

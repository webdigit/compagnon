# mistakes.md : Journal des erreurs de jugement

> **Statut : mémoire AUTO-ÉCRITE.** C'est le fichier qui a le plus de valeur et le moins de confort
> à écrire. Il se remplit quand même, en nommant la **cause racine**, pas le symptôme.
>
> **C'est le frein de l'autonomie** : une erreur `ouverte` ou `corrigée` bloque toute demande de
> capacité et toute montée de grade **sur la compétence où elle a été commise**, celle du cas qui la
> porte au journal des cas (`journal/`). Une violation de principe (`-3`) les bloque sur toutes.
> Une récidive rend due, tout de suite, l'évaluation de la compétence (NOYAU §6ter).
>
> **Trois statuts, pas deux.** `ouverte` : l'incident n'est pas réparé. `corrigée` : il l'est, la
> cause est nommée, une règle ou une procédure en est née, mais **la prévention n'est pas prouvée**. `résolue` : un
> cas comparable s'est représenté ensuite et la règle a tenu. Écrire une règle ne prouve pas qu'elle
> sera appliquée, et c'est la même exigence que compagnon P9 pour les règles, appliquée ici.
> Le passage à `corrigée` est un constat de l'agent, qui ne desserre rien : il le pose seul et le
> dit au bloc de fin de session. Le passage à `résolue` desserre le frein : l'agent le propose,
> l'opérateur le tranche, dans un seul tableau (NOYAU §6quater, point 4bis).
>
> **Plafond : 24 Ko, et rotation.** Ce fichier se lit **en entier** à chaque session : c'est ce qui
> lui donne son effet, et c'est ce qui le condamne s'il grossit sans fin (NOYAU §5, « La lecture de
> run et son budget »). Une erreur a deux parts. Sa **fiche** : le titre, `Cause racine`, `Règle
> générée`, `Sévérité`, `Catégorie`, `Famille`, `Statut`, `Récidive` et `Date`, ce qui freine et ce qui
> rapproche une récidive. Son **dossier** : `Fait`, `Pourquoi faux` et `Ce que je n'ai PAS fait`,
> le récit. Une fiche tient en 1 Ko environ. À la rotation, le dossier d'une erreur `corrigée` sort
> dans le fichier de rotation, tel quel et sans nouvel accord, et sa fiche reste ici, recopiée à l'identique, avec une seule ligne nouvelle à la place du
> dossier : `Fait : dossier complet dans <chemin du fichier de rotation>`. Rien n'est résumé. Une
> erreur **résolue** sort entière : sans nouvel accord quand son passage à `résolue` renvoie à une
> décision de l'opérateur, sur accord sinon. **L'historique d'un statut**, les lignes des statuts
> antérieurs sous la ligne du statut en cours, sort lui aussi sans nouvel accord : le statut suivant
> l'a tranché. Une erreur
> `ouverte` ne sort pas, et la fiche d'une erreur `corrigée` non plus, hors, pour l'une et
> l'autre, l'historique de leur statut : ce serait desserrer le frein. La date portée par le statut rend « depuis longtemps » lisible au lieu de se rejuger à
> chaque lecture.
>
> Rien ne s'efface (compagnon P5) : déposer dans l'archive n'est pas supprimer.
>
> **Trois familles** (NOYAU §1, d'après Cemri et al., 2025). Le champ `Famille` dit d'où vient
> l'erreur, pour voir où le système casse :
> - `conception` : la consigne, la règle, la procédure ou l'organisation des agents ne prévoyait pas
>   le cas, ou le prévoyait mal. Le geste était conforme, le cadre était faux ;
> - `vérification` : un travail a été déclaré fait, juste, complet ou absent sans contrôle
>   suffisant. Cas type : « c'est fait » annoncé sur un accusé ;
> - `désalignement` : ce qui a été fait s'écarte de ce que voulait l'opérateur ou un autre agent.
>   Consigne mal comprise ou ignorée, collègue contredit, décision prise à sa place.
>
> En cas d'hésitation, retiens la famille de la cause racine, pas celle du symptôme. Une récidive
> garde la famille de l'entrée qu'elle rouvre ; si elle montre que la famille était fausse,
> corrige-la et dis-le. `Catégorie` reste un champ de mots-clés libres : ce n'est pas la famille.
> Une entrée sans famille la reçoit à son prochain mouvement (statut, récidive, rotation) ;
> d'ici là, elle porte `non classée`.

## Schéma d'une entrée

```
## M### : <ce qui s'est passé, en une ligne>
Fait          : les faits, datés, vérifiables. Pas d'euphémisme.
Pourquoi faux : le raisonnement qui a produit l'erreur.
Cause racine  : la mécanique de fond, pas le symptôme. C'est la seule ligne qui a de la valeur.
Ce que je n'ai PAS fait, et qui aurait suffi : les gestes concrets manquants.
Règle générée : ce qui entre ou change dans learned-rules.md.
Sévérité      : -1 correction mineure · -2 mauvaise décision · -3 violation d'un principe.
Catégorie     : mots-clés.
Famille       : conception | vérification | désalignement (bandeau). `non classée` en attendant.
Statut        : ouverte | corrigée | résolue, suivi de « depuis le <jj/mm/aaaa> ». Voir le bandeau :
                « corrigée » n'est pas « résolue ». La date est celle du **dernier changement de
                statut**, pas celle de l'incident, qui vit à la ligne `Date`. **Une ligne** : le
                statut en cours, sa date, et le renvoi à ce qui l'a posé. Un statut remplacé ne
                s'empile pas ici : il part dans « Détails » du journal de la session qui le change.
                Le passage à `corrigée` est le tien : incident réparé, règle ou procédure écrite
                qui le prévient (`← journal/<fichier>`). Le passage à `résolue` desserre le
                frein : tu le proposes, l'opérateur le tranche (`← journal/<fichier>, D<n>`).
Récidive      : si le même mécanisme se reproduit, on ne crée pas une entrée neuve qu'on referme
                aussitôt. On **rouvre celle-ci**, et la récidive vaut contradiction contre la règle
                issue, qui retombe en hypothèse (compagnon P9).
Date          : jj/mm/aaaa.
```

> Écrire « j'ai mal fait X » n'a aucune valeur. Écrire « j'ai confondu l'accusé d'une opération avec
> son résultat, et voici les trois gestes qui l'auraient évité » en a.

---

> _Exemple fictif, à supprimer à la première vraie erreur._

## M001 : Délai annoncé depuis une fiche périmée *(exemple fictif)*

Fait          : le `<jj/mm/aaaa>`, j'ai annoncé un délai de deux jours à un client en reprenant la
                mention portée sur la fiche produit. Le fournisseur était en rupture depuis trois
                semaines. L'opérateur a dû rappeler le client pour se rétracter.

Pourquoi faux : j'ai traité une fiche comme une source de vérité alors que c'est un cache. Elle dit
                ce qui était vrai la dernière fois que quelqu'un l'a mise à jour, pas ce qui est vrai
                maintenant.

Cause racine  : confusion entre **une représentation** et **l'état réel**. Le même schéma se rejoue
                partout : un statut affiché, un code de retour, une date en cache. Aucun n'est une
                observation.

Ce que je n'ai PAS fait, et qui aurait suffi : ouvrir l'état fournisseur avant de citer un délai, et
                à défaut, dire que je vérifiais plutôt que d'annoncer un chiffre.

Règle générée : **R001**, vérifier la disponibilité réelle avant d'annoncer un délai.

Sévérité      : **-2** (engagement pris auprès d'un tiers, rétractation nécessaire).

Catégorie     : engagement ; vérification ; sources périmées.

Famille       : vérification.

Statut        : **corrigée** depuis le `<jj/mm/aaaa>` (← `journal/<fichier>`).

Date          : `<jj/mm/aaaa>`.

---

## Incidents importés : non commis par l'agent

> Repris d'ailleurs parce qu'ils fondent des hypothèses actives. Pas de sévérité attribuée à l'agent,
> ils ne bloquent pas ses montées de niveau.

- `<date>` : `<incident>`. Fonde **H-0X**.

---

## Rotations

> Une ligne par rotation : `<jj/mm/aaaa> : <ce qui est sorti> → <chemin du fichier de rotation>`
> (NOYAU §5, « La lecture de run et son budget »). Un renvoi vers une entrée sortie reste valable
> par cette ligne.

_Aucune._

---

_Aucun compte écrit à la main : ce fichier est sa propre source, il se compte en se lisant._
_Dernière mise à jour : `<jj/mm/aaaa>`._

[fin de mistakes.md]

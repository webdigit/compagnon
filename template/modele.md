# modele.md : Le modèle de l'agent

> **Statut : RÉGLAGE DE L'OPÉRATEUR.** Quel modèle utiliser, pour chaque IA où l'agent peut
> tourner. AIOS l'écrit quand l'opérateur choisit dans l'application, et le lit chaque fois qu'il
> ouvre une session. **L'agent n'a pas besoin de le lire** et ne le change que sous la dictée
> explicite de l'opérateur, jamais de lui-même.
>
> `automatique` : l'IA choisit son modèle, comme sans ce fichier. Un modèle choisi qui n'est pas,
> ou plus, disponible : AIOS remet la ligne à `automatique` et l'écrit sur la ligne `Remis en
> automatique`. Un modèle ne vaut que pour son IA, d'où une ligne chacune.
>
> **Forme fixe** (FORMAT.md du gabarit, section 5ter) : la clé en début de ligne, ` : `, la valeur
> seule. On change une valeur, jamais une clé.

Claude : automatique
Codex : automatique
Gemini : automatique

[fin de modele.md]

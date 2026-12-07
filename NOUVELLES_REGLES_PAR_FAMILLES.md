# Banque de nouvelles règles — classées par familles

Cette banque de 57 règles s'inspire des exemples fournis et est intégrée au jeu. Chaque partie tire une règle distincte par entreprise active ; ses cibles et ses paramètres sont choisis au démarrage et restent fixes pendant la partie. La huitième famille (N51 à N57) introduit des règles dont le régime change à un tour tiré au début de la partie.

## Conventions de lecture

- `[CIBLE PRINCIPALE]` désigne l'entreprise concernée par la règle. `[CIBLE A]` et `[CIBLE B]` désignent d'autres entreprises actives choisies au hasard, sans doublon dans la règle. Les cibles sont tirées au début de la partie et restent les mêmes jusqu'à la fin ; les lettres sont propres à chaque règle.
- Tout paramètre numérique entre crochets est tiré au hasard au début de chaque partie et reste fixe pendant celle-ci. Un même paramètre répété dans une règle garde la même valeur ; les paramètres d'une autre règle sont tirés séparément.
- `[TOUR_BASCULE]` est le tour où la règle adopte son second régime ; il est tiré en fonction du nombre total de tours de la partie.
- Les plages proposées ci-dessous couvrent les paramètres numériques de toutes les règles. Les valeurs sont tirées au hasard au début de la partie, selon le pas indiqué, et respectent les contraintes de chaque règle.
- Les montants en **euros (€)** sont des variations fixes du cours ; les variations en **%** s'appliquent au cours actuel.
- Dans les règles N30 à N39 et N42, l'écart entre achats et ventes de la cible détermine le sens du mouvement : plus d'achats entraîne une hausse, plus de ventes une baisse, et des volumes égaux ne changent pas le cours. L'historique ou le niveau du cours détermine le montant appliqué.
- Les seuils comptant des actions, des entreprises, des détentions ou des tours sont des entiers, sauf indication d'un pas différent.
- La règle est évaluée à la clôture du tour pour déterminer la variation du tour suivant.
- Pour N51 à N57, le premier régime s'applique jusqu'à la clôture du tour précédant `[TOUR_BASCULE]` ; le second s'applique à partir de la clôture de `[TOUR_BASCULE]` et détermine donc le cours du tour suivant.
- « Au tour précédent » désigne le dernier tour clôturé.
- Une baisse désigne une variation effective du cours après application du plancher de **1 €**. Si une entreprise est déjà à ce plancher, une perte théorique qui ne modifie pas son cours ne compte pas comme une baisse.
- Le volume d'achats ou de ventes est le nombre d'actions échangées pendant le tour.
- L'indice du marché est la moyenne des variations en pourcentage des entreprises actives.
- Les détentions totales sont la somme des positions nettes de tous les joueurs. Leur variation compare les positions après les ordres du tour aux positions avant ces ordres.
- Le marché désigne les entreprises actives dans la partie. Une hausse ou une baisse signifie une variation strictement positive ou négative ; une variation nulle est neutre.
- Les identifiants `N01` à `N50` et les nombres dans les titres de familles sont des repères éditoriaux, pas des paramètres de jeu.

## Plages de tirage proposées

- **Variations fixes :** `[MONTANT_HAUSSE]`, `[MONTANT_BAISSE]` et `[MONTANT_PAR_ACTION]` sont tirés entre **10 et 20 €**, par pas de **10 €**. Pour N30 à N39, N42 et N51 à N57, `[MONTANT_BASE]` est tiré entre **10 et 20 €** ; lorsqu'elles sont utilisées, les valeurs `[MONTANT_RENFORCE]` sont tirées entre **20 et 30 €**, par pas de **10 €**, et restent supérieures au montant de base.
- **Variations en pourcentage :** `[TAUX_HAUSSE]` et `[TAUX_BAISSE]` sont tirés entre **6 et 20 %**, par pas de **1 %**.
- **Tendances :** `[NB_TOURS]` est tiré entre **2 et 3 tours** ; `[SEUIL_HAUSSE]` entre **8 et 12 %** ; `[SEUIL_BAISSE]` entre **10 et 20 €** ; `[SEUIL_AMPLITUDE]` entre **10 et 20 %**. Les seuils en pourcentage avancent par pas de **1 %**, ceux en euros par pas de **10 €**.
- **Écart de marché :** `[SEUIL_MARCHE_HAUT]` et `[SEUIL_MARCHE_BAS]` sont tirés entre **1 et 3 %**, par pas de **1 %**. `[ECART_MIN_ENTREPRISES]` est tiré entre **1 et 2 entreprises** ; `[ECART_MIN_ACTIONS]` entre **1 et 3 actions**.
- **Ordres :** `[SEUIL_VENTES]` est tiré entre **2 et 4 actions**, `[SEUIL_VOLUME]` entre **3 et 7 actions**, `[SEUIL_ORDRES_NETS]` entre **4 et 7 actions**, `[SEUIL_ACHATS_MIN]` entre **1 et 3 actions**. `[MULTIPLICATEUR]` est tiré entre **1,5 et 2,5 fois**, par pas de **0,5**.
- **Comparaisons de cours :** `[SEUIL_ECART_COURS]` est tiré entre **5 et 20 %**, par pas de **1 %**.
- **Détentions :** `[SEUIL_VARIATION_DETENTIONS]` est tiré entre **3 et 5 actions**. Pour N24, N46 et N55, `[DETENTIONS_MIN]` est tiré entre **5 et 8 actions** et `[DETENTIONS_MAX]` entre **12 et 18 actions** ; pour N29, ils sont tirés entre **2 et 4 actions** et entre **8 et 14 actions** respectivement. Dans tous les cas, le maximum doit dépasser le minimum d'au moins **5 actions**. `[SEUIL_DETENTIONS_BASSES]` est tiré entre **1 et 2 actions**. `[SEUIL_POSITION_NETTE]` est tiré entre **-2 et 2 actions** si la vente à découvert est autorisée, et entre **0 et 2 actions** sinon, afin que les deux issues restent atteignables.
- **Cours :** `[SEUIL_COURS_BAS]` est tiré entre **150 et 250 €**, `[SEUIL_COURS_HAUT]` entre **400 et 600 €**, et `[SEUIL_FRANCHISSEMENT]` entre **200 et 400 €**, par pas de **10 €**. Pour N39, `[COURS_MIN]` est tiré entre **100 et 200 €** et `[COURS_MAX]` entre **200 et 400 €**, par pas de **10 €**, avec un écart minimal de **10 €** entre les deux.
- **Régimes temporels :** `[TOUR_BASCULE]` est un entier compris entre `max(3, plafond(25 % du nombre total de tours))` et `min(nombre total de tours - 2, plancher(60 % du nombre total de tours))`. Cela laisse au moins deux tours avant et après le changement ; pour les parties de **12, 24 et 48 tours**, les plages sont respectivement **3–7**, **6–14** et **12–28**.

## Famille 1 — Largeur et direction du marché (7 règles)

### N01 — [CIBLE PRINCIPALE]
Si une majorité stricte des entreprises actives a progressé au tour précédent, le cours gagne **+[TAUX_HAUSSE] %**. Si une majorité stricte a baissé, il perd **-[TAUX_BAISSE] %**. Sinon, il ne varie pas.

### N02 — [CIBLE PRINCIPALE]
Si l'indice du marché était positif au tour précédent, **+[TAUX_HAUSSE] %** ; sinon, **-[TAUX_BAISSE] %**.

### N03 — [CIBLE PRINCIPALE]
Si les entreprises en hausse sont au moins aussi nombreuses que celles en baisse au tour précédent, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N04 — [CIBLE PRINCIPALE]
Si le nombre d'entreprises en hausse dépasse celui des entreprises en baisse d'au moins **[ECART_MIN_ENTREPRISES] entreprises**, **+[MONTANT_HAUSSE] €**. Si l'inverse est vrai, **-[MONTANT_BAISSE] €**. Sinon, pas de variation.

### N05 — [CIBLE PRINCIPALE]
Si la variation moyenne du marché au tour précédent dépasse **+[SEUIL_MARCHE_HAUT] %**, **+[TAUX_HAUSSE] %** ; si elle est inférieure à **-[SEUIL_MARCHE_BAS] %**, **-[TAUX_BAISSE] %** ; sinon, pas de variation.

### N06 — [CIBLE PRINCIPALE]
Si le volume total des achats du marché dépasse celui des ventes, **+[TAUX_HAUSSE] %**. Si les ventes dépassent les achats, **-[TAUX_BAISSE] %** ; à égalité, pas de variation.

### N07 — [CIBLE PRINCIPALE]
Si l'indice du marché est supérieur à sa moyenne des **[NB_TOURS] derniers tours**, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

## Famille 2 — Comparaisons entre entreprises (7 règles)

### N08 — [CIBLE PRINCIPALE]
Si le cours de [CIBLE A] a progressé au tour précédent, **+[TAUX_HAUSSE] %** ; sinon, **-[TAUX_BAISSE] %**.

### N09 — [CIBLE PRINCIPALE]
Si son volume d'achats du tour dépasse celui de [CIBLE A], **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N10 — [CIBLE PRINCIPALE]
Si son volume de ventes est inférieur à celui de [CIBLE A], **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N11 — [CIBLE PRINCIPALE]
Si sa variation en pourcentage au tour précédent est supérieure à celle de [CIBLE A], **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N12 — [CIBLE PRINCIPALE]
Si son cours actuel dépasse celui de [CIBLE A] d'au moins **[SEUIL_ECART_COURS] %**, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N13 — [CIBLE PRINCIPALE]
Si [CIBLE A] a baissé et [CIBLE B] a progressé au tour précédent, **+[TAUX_HAUSSE] %** ; sinon, **-[TAUX_BAISSE] %**.

### N14 — [CIBLE PRINCIPALE]
Si la moyenne des variations de [CIBLE A] et [CIBLE B] au tour précédent est positive, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

## Famille 3 — Volumes d'ordres et absence d'activité (8 règles)

### N15 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N16 — [CIBLE PRINCIPALE]
Si personne n'achète son action pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N17 — [CIBLE PRINCIPALE]
Si au moins **[SEUIL_VENTES] actions** sont vendues pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N18 — [CIBLE PRINCIPALE]
Pour chaque action nette achetée pendant le tour, **+[MONTANT_PAR_ACTION] €** ; pour chaque action nette vendue, **-[MONTANT_PAR_ACTION] €**. Aucun ordre net ne produit aucune variation.

### N19 — [CIBLE PRINCIPALE]
Si le total de ses achats et ventes atteint au moins **[SEUIL_VOLUME] actions** pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N20 — [CIBLE PRINCIPALE]
Si son volume d'achats dépasse d'au moins **[ECART_MIN_ACTIONS] actions** le volume moyen d'achats par entreprise active, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N21 — [CIBLE PRINCIPALE]
Si au moins **[SEUIL_ACHATS_MIN] actions** sont achetées et que le volume total d'achats du marché atteint au moins **[MULTIPLICATEUR] fois** son volume total de ventes, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N22 — [CIBLE PRINCIPALE]
Si aucun ordre n'est passé sur son action pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

## Famille 4 — Détentions et évolution des portefeuilles (7 règles)

### N23 — [CIBLE PRINCIPALE]
Pour chaque action nette ajoutée aux détentions totales pendant le tour, **-[MONTANT_PAR_ACTION] €** ; pour chaque action nette retirée, **+[MONTANT_PAR_ACTION] €**. Une détention inchangée ne produit aucune variation.

### N24 — [CIBLE PRINCIPALE]
Si les détentions totales après les ordres sont comprises entre **[DETENTIONS_MIN] et [DETENTIONS_MAX] actions inclusivement**, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N25 — [CIBLE PRINCIPALE]
Si ses détentions nettes totales augmentent d'au moins **[SEUIL_VARIATION_DETENTIONS] actions**, **-[MONTANT_PAR_ACTION] € par action nette ajoutée**. Si elles diminuent d'au moins **[SEUIL_VARIATION_DETENTIONS] actions**, **+[MONTANT_PAR_ACTION] € par action nette retirée**. Pour une variation plus faible, **-[MONTANT_BAISSE] €**.

### N26 — [CIBLE PRINCIPALE]
Si les détentions nettes totales sont inférieures à **[SEUIL_DETENTIONS_BASSES] actions**, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N27 — [CIBLE PRINCIPALE]
Si la somme des positions nettes de tous les joueurs sur son action est égale à **[SEUIL_POSITION_NETTE] actions** après les ordres, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N28 — [CIBLE PRINCIPALE]
Si les détentions nettes totales diminuent pendant le tour, **+[MONTANT_PAR_ACTION] € par action nette retirée** ; sinon, **-[MONTANT_BAISSE] €**.

### N29 — [CIBLE PRINCIPALE]
Si les détentions totales après les ordres sont comprises entre **[DETENTIONS_MIN] et [DETENTIONS_MAX] actions inclusivement** et ont augmenté pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

## Famille 5 — Tendances, séries et retournements (7 règles)

### N30 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si son cours a progressé lors des **[NB_TOURS] tours précédents**, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N31 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si son cours a baissé au tour précédent, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N32 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si sa hausse au tour précédent a atteint au moins **[SEUIL_HAUSSE] %**, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N33 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si son cours a baissé d'au moins **[SEUIL_BAISSE] €** au tour précédent, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N34 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si son cours a progressé lors de chacun des **[NB_TOURS] tours précédents** ou s'il a baissé lors de chacun d'eux, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N35 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si l'amplitude de sa variation au tour précédent a dépassé **[SEUIL_AMPLITUDE] %**, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N36 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si son cours a rebondi au tour précédent après une baisse le tour d'avant, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

## Famille 6 — Niveaux de cours et zones de prix (7 règles)

### N37 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Lorsque son cours actuel est inférieur à **[SEUIL_COURS_BAS] €**, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N38 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Lorsque son cours actuel dépasse **[SEUIL_COURS_HAUT] €**, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N39 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Lorsque son cours actuel est compris entre **[COURS_MIN] et [COURS_MAX] € inclusivement**, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N40 — [CIBLE PRINCIPALE]
Si son cours est inférieur au cours moyen du marché, **+[TAUX_HAUSSE] %** ; sinon, **-[TAUX_BAISSE] %**.

### N41 — [CIBLE PRINCIPALE]
Si son cours actuel est supérieur d'au moins **[SEUIL_ECART_COURS] %** à celui de [CIBLE A], **-[MONTANT_BAISSE] €** ; sinon, **+[MONTANT_HAUSSE] €**.

### N42 — [CIBLE PRINCIPALE]
Si ses achats dépassent ses ventes pendant le tour, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. Si son cours a franchi **[SEUIL_FRANCHISSEMENT] €** à la hausse au tour précédent, utiliser plutôt **[MONTANT_RENFORCE] €** dans le sens des ordres. À égalité, pas de variation.

### N43 — [CIBLE PRINCIPALE]
Si son cours actuel est le plus bas du marché, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

## Famille 7 — Conditions combinées (7 règles)

### N44 — [CIBLE PRINCIPALE]
Si personne n'a acheté son action pendant le tour et que la majorité du marché a progressé au tour précédent, **+[TAUX_HAUSSE] %** ; sinon, **-[TAUX_BAISSE] %**.

### N45 — [CIBLE PRINCIPALE]
Si ses achats dépassent ceux de [CIBLE A] et que [CIBLE A] a baissé au tour précédent, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N46 — [CIBLE PRINCIPALE]
Si aucune action n'a été vendue pendant le tour et que ses détentions totales sont comprises entre **[DETENTIONS_MIN] et [DETENTIONS_MAX] actions inclusivement**, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N47 — [CIBLE PRINCIPALE]
Si le volume d'achats de [CIBLE A] dépasse le sien et que son cours a baissé au tour précédent, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N48 — [CIBLE PRINCIPALE]
Si [CIBLE A] a baissé au tour précédent et que personne n'a vendu [CIBLE PRINCIPALE] pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N49 — [CIBLE PRINCIPALE]
Si la majorité du marché a baissé au tour précédent et que ses achats dépassent ses ventes pendant le tour, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

### N50 — [CIBLE PRINCIPALE]
Si ses détentions totales ont diminué pendant le tour alors que son cours a progressé au tour précédent, **+[MONTANT_HAUSSE] €** ; sinon, **-[MONTANT_BAISSE] €**.

## Famille 8 — Régimes évolutifs au cours de la partie (7 règles)

Les règles de cette famille changent de condition ou de réaction au tour `[TOUR_BASCULE]`. Dans chaque régime, les ordres des joueurs peuvent conduire à une hausse comme à une baisse ; certaines règles font aussi varier le cours en cas d'inaction.

### N51 — Inversion de l'effet des ordres
Avant `[TOUR_BASCULE]`, si les achats de [CIBLE PRINCIPALE] dépassent ses ventes pendant le tour, **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, **-[MONTANT_BASE] €**. À partir de `[TOUR_BASCULE]`, l'effet s'inverse et se renforce : les achats nets entraînent **-[MONTANT_RENFORCE] €**, les ventes nettes **+[MONTANT_RENFORCE] €**. À l'équilibre, pas de variation.

### N52 — Seuil d'ordres évolutif
Avant `[TOUR_BASCULE]`, si les achats de [CIBLE PRINCIPALE] dépassent ses ventes d'au moins **[SEUIL_ORDRES_NETS] actions**, le cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats d'au moins autant, il perd **-[MONTANT_BASE] €**. À partir de `[TOUR_BASCULE]`, le seuil passe à **[SEUIL_ACHATS_MIN] actions** et le montant à **[MONTANT_RENFORCE] €**, dans le sens des ordres nets. Sous le seuil en vigueur, pas de variation.

### N53 — L'inaction devient pénalisante
Avant `[TOUR_BASCULE]`, les achats nets de [CIBLE PRINCIPALE] entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €** ; aucun ordre net ne change le cours. À partir de `[TOUR_BASCULE]`, ces effets liés aux ordres restent les mêmes, mais l'absence totale d'achats et de ventes entraîne **-[MONTANT_RENFORCE] €**.

### N54 — Passage des euros aux pourcentages
Avant `[TOUR_BASCULE]`, des achats nets sur [CIBLE PRINCIPALE] entraînent **+[MONTANT_BASE] €** et des ventes nettes **-[MONTANT_BASE] €**. À partir de `[TOUR_BASCULE]`, les achats nets entraînent **+[TAUX_HAUSSE] %** et les ventes nettes **-[TAUX_BAISSE] %** du cours actuel. À l'équilibre, pas de variation dans les deux régimes.

### N55 — Du volume aux détentions
Avant `[TOUR_BASCULE]`, si les achats de [CIBLE A] dépassent ses ventes pendant le tour, [CIBLE PRINCIPALE] gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, [CIBLE PRINCIPALE] perd **-[MONTANT_BASE] €**. À partir de `[TOUR_BASCULE]`, si les détentions totales de [CIBLE PRINCIPALE] après les ordres sont comprises entre **[DETENTIONS_MIN] et [DETENTIONS_MAX] actions inclusivement**, elle gagne **+[MONTANT_RENFORCE] €** ; sinon, elle perd **-[MONTANT_BASE] €**.

### N56 — La tendance se retourne
Avant `[TOUR_BASCULE]`, si le cours de [CIBLE A] a progressé au tour précédent, [CIBLE PRINCIPALE] gagne **+[MONTANT_BASE] €** ; s'il a baissé, elle perd **-[MONTANT_BASE] €**. À partir de `[TOUR_BASCULE]`, cette relation s'inverse et se renforce : une hausse de [CIBLE A] entraîne **-[MONTANT_RENFORCE] €**, une baisse entraîne **+[MONTANT_RENFORCE] €**. Une variation nulle de [CIBLE A] n'entraîne aucun changement dans les deux régimes.

### N57 — Du flux individuel au mouvement du marché
Avant `[TOUR_BASCULE]`, si les achats de [CIBLE PRINCIPALE] dépassent ses ventes, son cours gagne **+[MONTANT_BASE] €** ; si ses ventes dépassent ses achats, il perd **-[MONTANT_BASE] €**. À partir de `[TOUR_BASCULE]`, si une majorité stricte des entreprises actives reçoit plus d'achats que de ventes, [CIBLE PRINCIPALE] gagne **+[MONTANT_RENFORCE] €** ; si une majorité stricte reçoit plus de ventes que d'achats, elle perd **-[MONTANT_RENFORCE] €**. En l'absence de majorité dans un sens ou dans l'autre, pas de variation.

## Notes pour une future implémentation

- Les familles regroupent des règles de marché, de comparaison, de volume, de détention, de tendance, de seuil, de combinaison et de régime temporel.
- N01 à N57 sont intégrées au jeu.
- Toutes les règles ont au moins une issue haussière et une issue baissière ; certaines proposent aussi une issue neutre.
- Les règles dépendant des cours ou tendances passés sont influençables indirectement par les décisions des tours précédents. Les règles de volume et de détention réagissent directement aux ordres du tour.
- Les règles temporelles N51 à N57 gardent un impact possible des décisions des joueurs dans chacun de leurs deux régimes, y compris via l'absence d'ordres pour N53.
- Les plages de tirage de N51 à N57 sont implémentées et pourront être ajustées à l'économie du jeu.

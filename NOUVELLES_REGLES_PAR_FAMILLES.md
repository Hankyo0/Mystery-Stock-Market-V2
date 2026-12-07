# Banque de nouvelles règles — classées par familles

La banque de 71 règles est intégrée au jeu. Chaque partie tire une règle distincte par entreprise active ; ses cibles et ses paramètres sont choisis au démarrage et restent fixes pendant la partie. Les règles N58 à N64 adaptent leurs effets au cours de l'entreprise, et les règles N65 à N71 au nombre d'actions détenues.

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
- Les identifiants `N01` à `N71` et les nombres dans les titres de familles sont des repères éditoriaux, pas des paramètres de jeu.

## Plages de tirage proposées

- **Variations fixes :** `[MONTANT_HAUSSE]`, `[MONTANT_BAISSE]` et `[MONTANT_PAR_ACTION]` sont tirés entre **10 et 20 €**, par pas de **10 €**. Pour N30 à N39, N42 et N51 à N71, `[MONTANT_BASE]` est tiré entre **10 et 20 €** ; lorsqu'elles sont utilisées, les valeurs `[MONTANT_RENFORCE]` sont tirées entre **20 et 30 €**, par pas de **10 €**, et restent supérieures au montant de base.
- **Variations en pourcentage :** `[TAUX_HAUSSE]` et `[TAUX_BAISSE]` sont tirés entre **6 et 20 %**, par pas de **1 %**.
- **Tendances :** `[NB_TOURS]` est tiré entre **2 et 3 tours** ; `[SEUIL_HAUSSE]` entre **8 et 12 %** ; `[SEUIL_BAISSE]` entre **10 et 20 €** ; `[SEUIL_AMPLITUDE]` entre **10 et 20 %**. Les seuils en pourcentage avancent par pas de **1 %**, ceux en euros par pas de **10 €**.
- **Écart de marché :** `[SEUIL_MARCHE_HAUT]` et `[SEUIL_MARCHE_BAS]` sont tirés entre **1 et 3 %**, par pas de **1 %**. `[ECART_MIN_ENTREPRISES]` est tiré entre **1 et 2 entreprises** ; `[ECART_MIN_ACTIONS]` entre **1 et 3 actions**.
- **Ordres :** `[SEUIL_VENTES]` est tiré entre **2 et 4 actions**, `[SEUIL_VOLUME]` entre **3 et 7 actions**, `[SEUIL_ORDRES_NETS]` entre **4 et 7 actions**, `[SEUIL_ACHATS_MIN]` entre **1 et 3 actions**. `[MULTIPLICATEUR]` est tiré entre **1,5 et 2,5 fois**, par pas de **0,5**.
- **Comparaisons de cours :** `[SEUIL_ECART_COURS]` est tiré entre **5 et 20 %**, par pas de **1 %**.
- **Détentions :** `[SEUIL_VARIATION_DETENTIONS]` est tiré entre **3 et 5 actions**. Pour N24, N46 et N55, `[DETENTIONS_MIN]` est tiré entre **5 et 8 actions** et `[DETENTIONS_MAX]` entre **12 et 18 actions** ; pour N29, ils sont tirés entre **2 et 4 actions** et entre **8 et 14 actions** respectivement. Dans ces règles, le maximum dépasse le minimum d'au moins **5 actions**. Pour N65 à N71, les seuils s'adaptent à la taille de la partie : on calcule `R = max(1, plancher(nombre de participants (bots compris) × capital de départ par joueur / (100 € × nombre d'entreprises actives)))`. Le capital de départ par joueur est celui du jeu (**1 000 €** ou **1 500 €**) et le cours de départ est **100 €** ; `R` estime donc la détention moyenne possible par entreprise si le capital était réparti également. `[DETENTIONS_MIN]` est tiré entre `max(1, plafond(R / 2))` et `R`. Pour N65 à N70, la borne basse de `[DETENTIONS_MAX]` est `max([DETENTIONS_MIN] + 1, plafond(1,25 × R))` et sa borne haute est `max(borne basse, plancher(1,75 × R))`. Par exemple, `R` vaut **2, 5, 15 et 28** pour **1, 2, 6 et 15 participants** respectivement ; même en solo, la borne haute reste atteignable avec le capital de départ, et les seuils augmentent avec le nombre de joueurs. `[SEUIL_DETENTIONS_BASSES]` est tiré entre **1 et 2 actions**. `[SEUIL_POSITION_NETTE]` est tiré entre **-2 et 2 actions** si la vente à découvert est autorisée, et entre **0 et 2 actions** sinon, afin que les deux issues restent atteignables.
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

## Famille 9 — Réactions au niveau du cours (7 règles proposées)

Le régime de chaque règle dépend du cours actuel de [CIBLE PRINCIPALE]. Les seuils restent fixes pendant la partie, mais les joueurs peuvent faire passer le cours d'une zone à l'autre par leurs ordres. Dans chaque zone, les achats et les ventes peuvent entraîner une hausse ou une baisse ; certaines règles prévoient aussi une conséquence à l'inaction.

### N58 — Les ordres s'inversent au-dessus du seuil
Tant que le cours de [CIBLE PRINCIPALE] est inférieur à **[SEUIL_COURS_BAS] €**, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. Dès que le cours atteint ce seuil, l'effet s'inverse et se renforce : les achats nets entraînent **-[MONTANT_RENFORCE] €** et les ventes nettes **+[MONTANT_RENFORCE] €**. À l'équilibre, pas de variation.

### N59 — Une réaction plus forte aux cours élevés
Si le cours de [CIBLE PRINCIPALE] est inférieur à **[SEUIL_COURS_BAS] €**, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. À partir de ce seuil, les mêmes ordres entraînent respectivement **+[MONTANT_RENFORCE] €** et **-[MONTANT_RENFORCE] €**. À l'équilibre, pas de variation.

### N60 — Des euros aux pourcentages selon le cours
Sous **[SEUIL_COURS_BAS] €**, les achats nets sur [CIBLE PRINCIPALE] entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. À partir de ce seuil, les achats nets entraînent **+[TAUX_HAUSSE] %** et les ventes nettes **-[TAUX_BAISSE] %** du cours actuel. À l'équilibre, pas de variation dans les deux zones.

### N61 — Un corridor de cours à effet inversé
Si le cours de [CIBLE PRINCIPALE] est compris entre **[COURS_MIN] et [COURS_MAX] € inclusivement**, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. En dessous ou au-dessus de ce corridor, l'effet s'inverse et se renforce : les achats nets entraînent **-[MONTANT_RENFORCE] €** et les ventes nettes **+[MONTANT_RENFORCE] €**. À l'équilibre, pas de variation.

### N62 — Le seuil d'ordres dépend du cours
Sous **[SEUIL_COURS_BAS] €**, tout déséquilibre net des ordres sur [CIBLE PRINCIPALE] fait varier le cours de **[MONTANT_BASE] €** dans le sens des ordres ; à l'équilibre, pas de variation. À partir du seuil, il faut un écart d'au moins **[SEUIL_ORDRES_NETS] actions** entre achats et ventes pour déclencher **+[MONTANT_RENFORCE] €** en cas d'achats nets ou **-[MONTANT_RENFORCE] €** en cas de ventes nettes. En dessous de cet écart, pas de variation.

### N63 — L'inaction dépend de la zone de prix
Sous **[SEUIL_COURS_BAS] €**, les achats nets entraînent **+[MONTANT_BASE] €**, les ventes nettes **-[MONTANT_BASE] €** et l'absence totale d'ordres **+[MONTANT_RENFORCE] €**. À partir du seuil, les effets des achats et des ventes s'inversent et se renforcent ; l'absence totale d'ordres entraîne **-[MONTANT_RENFORCE] €**. À l'équilibre avec des ordres des deux côtés, pas de variation.

### N64 — Le passage du seuil inverse l'influence d'une autre entreprise
Sous **[SEUIL_COURS_BAS] €**, les achats nets de [CIBLE A] entraînent **+[MONTANT_BASE] €** sur [CIBLE PRINCIPALE] et les ventes nettes de [CIBLE A] entraînent **-[MONTANT_BASE] €**. À partir de ce seuil, la relation s'inverse et se renforce : les achats nets de [CIBLE A] entraînent **-[MONTANT_RENFORCE] €** et ses ventes nettes **+[MONTANT_RENFORCE] €**. À l'équilibre sur [CIBLE A], pas de variation.

## Famille 10 — Réactions au nombre d'actions détenues (7 règles proposées)

Dans cette famille, les détentions désignent le nombre total d'actions nettes de [CIBLE PRINCIPALE] détenues par l'ensemble des joueurs après leurs ordres du tour. Les achats et les ventes modifient ces détentions et peuvent donc faire basculer la règle entre ses régimes. Dans chaque régime, les joueurs peuvent provoquer une hausse ou une baisse du cours.

### N65 — L'effet des ordres s'inverse quand l'entreprise est détenue
Lorsque les détentions totales de [CIBLE PRINCIPALE] sont inférieures à **[DETENTIONS_MIN] actions**, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. À partir de **[DETENTIONS_MIN] actions**, l'effet s'inverse et se renforce : les achats nets entraînent **-[MONTANT_RENFORCE] €** et les ventes nettes **+[MONTANT_RENFORCE] €**. À l'équilibre, pas de variation.

### N66 — Trois niveaux de détention
Si les détentions totales de [CIBLE PRINCIPALE] sont inférieures à **[DETENTIONS_MIN] actions**, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. Entre **[DETENTIONS_MIN] et [DETENTIONS_MAX] actions inclusivement**, ces effets sont renforcés à **+[MONTANT_RENFORCE] €** et **-[MONTANT_RENFORCE] €**. Au-dessus de **[DETENTIONS_MAX] actions**, leur sens s'inverse : les achats nets entraînent **-[MONTANT_RENFORCE] €** et les ventes nettes **+[MONTANT_RENFORCE] €**. À l'équilibre, pas de variation.

### N67 — Le franchissement d'un seuil fait bouger le cours
Si les détentions de [CIBLE PRINCIPALE] passent, après les ordres, de moins de **[DETENTIONS_MIN] actions** à au moins ce seuil, le cours gagne **+[MONTANT_RENFORCE] €**. Si elles passent d'au moins **[DETENTIONS_MIN] actions** à moins que ce seuil, il perd **-[MONTANT_RENFORCE] €**. Sans franchissement, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €** ; à l'équilibre, pas de variation.

### N68 — L'inaction dépend du portefeuille collectif
Quand les détentions totales de [CIBLE PRINCIPALE] sont inférieures à **[DETENTIONS_MIN] actions**, l'absence totale d'ordres entraîne **+[MONTANT_RENFORCE] €** ; les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. À partir de **[DETENTIONS_MIN] actions**, l'absence totale d'ordres entraîne **-[MONTANT_RENFORCE] €**, tandis que les achats nets entraînent **-[MONTANT_BASE] €** et les ventes nettes **+[MONTANT_BASE] €**. À l'équilibre avec des ordres des deux côtés, pas de variation.

### N69 — Le cours réagit au changement des détentions
Si les détentions totales de [CIBLE PRINCIPALE] augmentent pendant le tour et atteignent au moins **[DETENTIONS_MIN] actions**, le cours gagne **+[MONTANT_RENFORCE] €**. Si elles diminuent et passent sous ce seuil, il perd **-[MONTANT_RENFORCE] €**. Dans les autres cas, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €** ; à l'équilibre, pas de variation.

### N70 — La zone de détention change le sens du flux
Tant que les détentions totales de [CIBLE PRINCIPALE] restent inférieures à **[DETENTIONS_MAX] actions**, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. Dès qu'elles atteignent ou dépassent ce seuil, l'effet s'inverse : les achats nets entraînent **-[MONTANT_RENFORCE] €** et les ventes nettes **+[MONTANT_RENFORCE] €**. À l'équilibre, pas de variation.

### N71 — Les ordres pèsent davantage quand les détentions sont faibles
Lorsque les détentions totales de [CIBLE PRINCIPALE] sont inférieures à **[DETENTIONS_MIN] actions**, tout achat net entraîne **+[MONTANT_RENFORCE] €** et toute vente nette **-[MONTANT_RENFORCE] €**. À partir de ce seuil, les achats nets entraînent **+[MONTANT_BASE] €** et les ventes nettes **-[MONTANT_BASE] €**. À l'équilibre, pas de variation.

## Scénarios de partie à quatre entreprises

Chaque scénario attribue une règle différente à **Alpha, Bêta, Gamma et Delta**, les quatre premières entreprises actives. Les paramètres restent tirés dans les plages déjà définies et fixes pour la partie. Les cibles des règles qui en utilisent sont indiquées dans le scénario. Ces compositions sont disponibles dans le menu **Scénario** de l'accueil ; le choix **Aléatoire** conserve le tirage habituel des règles.

### 1 — Le dernier virage

| Entreprise | Règle |
|---|---|
| Alpha | **N51 — Inversion de l'effet des ordres** |
| Bêta | **N56 — La tendance de la cible A se retourne** ; cible A : **Alpha** |
| Gamma | **N60 — La réaction passe des euros aux pourcentages selon le cours** |
| Delta | **N67 — Le franchissement d'un seuil de détention fait bouger le cours** |

Ce scénario fait évoluer le comportement du marché pendant la partie : Alpha change de régime à `[TOUR_BASCULE]`, tandis que Bêta suit d'abord puis inverse sa réaction aux variations d'Alpha. Gamma rend les mouvements plus sensibles quand son cours franchit son seuil ; Delta réagit aux décisions collectives qui font passer ses détentions au-dessus ou au-dessous de `[DETENTIONS_MIN]`. Les joueurs doivent donc adapter leur stratégie au temps, aux autres entreprises, au cours et aux détentions.

### 2 — L'ivresse des sommets

| Entreprise | Règle |
|---|---|
| Alpha | **N59 — Une réaction plus forte aux cours élevés** |
| Bêta | **N61 — Un corridor de cours à effet inversé** |
| Gamma | **N64 — Le passage du seuil inverse l'influence d'une autre entreprise** ; cible A : **Alpha** |
| Delta | **N70 — La zone de détention change le sens du flux** |

N59 peut amplifier une hausse comme une baisse quand Alpha devient cher. N61 introduit une zone de cours où les ordres ont un effet normal, mais le renverse hors de son corridor. Gamma ajoute une dépendance directe aux ordres passés sur Alpha, qui s'inverse quand son propre cours franchit son seuil. Enfin, N70 oppose une limite liée à la concentration des détentions. Le scénario combine ainsi emballement, contagion entre entreprises et forces de correction.

### 3 — Le silence des foules

| Entreprise | Règle |
|---|---|
| Alpha | **N62 — Le seuil d'ordres dépend du cours** |
| Bêta | **N63 — L'inaction dépend de la zone de prix** |
| Gamma | **N68 — L'inaction dépend du portefeuille collectif** |
| Delta | **N69 — Le cours réagit aux changements de détentions** |

Ce scénario met l'accent sur les choix collectifs du tour : un petit déséquilibre d'ordres peut suffire à faible cours sur Alpha, mais pas à cours élevé ; l'absence d'ordres peut faire monter ou baisser Bêta et Gamma selon leur situation ; les achats ou ventes qui font franchir un seuil de détention peuvent provoquer un mouvement renforcé sur Delta. Il crée des dilemmes de coordination et d'abstention, tout en laissant aux joueurs la possibilité d'influencer les quatre cours.

### 4 — Les fils invisibles

| Entreprise | Règle |
|---|---|
| Alpha | **N14 — La moyenne des variations de deux entreprises influence son cours** ; cible A : **Bêta**, cible B : **Gamma** |
| Bêta | **N21 — Le cours réagit au volume total d'achats et de ventes** |
| Gamma | **N30 — Les ordres suivent une hausse soutenue** |
| Delta | **N49 — Les achats peuvent contrer une baisse générale** |

N14 donne un signal à partir de l'évolution récente de Bêta et Gamma. N21 récompense un déséquilibre marqué des achats à l'échelle du marché, tandis que N30 renforce les ordres de Gamma après une série de hausses. N49 offre une incitation contrariante sur Delta quand la majorité des entreprises baisse. Les joueurs peuvent ainsi arbitrer entre suivre la tendance, exploiter les volumes et acheter à contre-courant.

## Scénarios de partie à huit entreprises

Ces scénarios utilisent **Alpha, Bêta, Gamma, Delta, Epsilon, Zêta, Êta et Thêta**, avec une règle différente pour chacune. Une partie doit compter au moins **huit participants, bots compris**, pour activer les huit entreprises. Les paramètres restent tirés dans les plages déjà définies ; les cibles indiquées sont fixes. Ces compositions sont disponibles dans le menu **Scénario** de l'accueil ; **Aléatoire** reste le choix par défaut.

### 1 — L'horloge des marchés

| Entreprise | Règle |
|---|---|
| Alpha | **N51 — Inversion de l'effet des ordres** |
| Bêta | **N56 — La tendance se retourne** ; cible A : **Alpha** |
| Gamma | **N54 — Passage des euros aux pourcentages** |
| Delta | **N55 — Du volume aux détentions** ; cible A : **Epsilon** |
| Epsilon | **N67 — Le franchissement d'un seuil fait bouger le cours** |
| Zêta | **N60 — Des euros aux pourcentages selon le cours** |
| Êta | **N64 — Le passage du seuil inverse l'influence d'une autre entreprise** ; cible A : **Alpha** |
| Thêta | **N62 — Le seuil d'ordres dépend du cours** |

Ce scénario combine trois types d'évolution : le temps (N51, N54, N55 et N56), le niveau du cours (N60 et N62) et les détentions (N67). Les dépendances croisées empêchent ces changements de fonctionner en vase clos : Bêta et Êta réagissent à Alpha, tandis que Delta commence par suivre les ordres d'Epsilon avant de réagir à ses propres détentions. Les tours de bascule étant tirés séparément, la partie ne change pas de régime partout au même moment.

### 2 — Le chant des sirènes

| Entreprise | Règle |
|---|---|
| Alpha | **N59 — Une réaction plus forte aux cours élevés** |
| Bêta | **N61 — Un corridor de cours à effet inversé** |
| Gamma | **N58 — Les ordres s'inversent au-dessus du seuil** |
| Delta | **N64 — Le passage du seuil inverse l'influence d'une autre entreprise** ; cible A : **Alpha** |
| Epsilon | **N66 — Trois niveaux de détention** |
| Zêta | **N70 — La zone de détention change le sens du flux** |
| Êta | **N42 — Franchissement d'un seuil de cours** |
| Thêta | **N43 — Réaction au cours le plus bas du marché** |

N59 peut amplifier les mouvements d'Alpha à cours élevé, alors que N58 et N61 inversent les effets des ordres dans certaines zones de prix. Delta ajoute une transmission depuis Alpha ; Epsilon et Zêta introduisent des retournements liés aux détentions, et Êta réagit au franchissement d'un seuil précis. N43 offre une force de rappel pour l'entreprise la moins chère. Cette combinaison met en tension les boucles d'emballement et plusieurs mécanismes susceptibles de les corriger.

### 3 — L'assemblée muette

| Entreprise | Règle |
|---|---|
| Alpha | **N62 — Le seuil d'ordres dépend du cours** |
| Bêta | **N63 — L'inaction dépend de la zone de prix** |
| Gamma | **N68 — L'inaction dépend du portefeuille collectif** |
| Delta | **N69 — Le cours réagit au changement des détentions** |
| Epsilon | **N21 — Achats et ventes totaux du marché** |
| Zêta | **N20 — Achats comparés à la moyenne du marché** |
| Êta | **N57 — Du flux individuel au mouvement du marché** |
| Thêta | **N49 — Les achats peuvent contrer une baisse générale** |

Les quatre premières règles mettent en jeu les volumes et les détentions propres à une entreprise ; les quatre suivantes relient les décisions au marché entier ou à son évolution. L'inaction peut elle-même faire varier Bêta et Gamma, tandis que des achats concentrés, une majorité de flux ou une baisse générale influencent d'autres cours. Les joueurs doivent arbitrer entre agir seuls, coordonner leurs achats et ventes, ou s'abstenir.

### 4 — Le réseau des augures

| Entreprise | Règle |
|---|---|
| Alpha | **N14 — Moyenne des variations de deux entreprises** ; cible A : **Bêta**, cible B : **Gamma** |
| Bêta | **N30 — Renforcement des ordres après une hausse soutenue** |
| Gamma | **N32 — Renforcement des ordres après une forte hausse** |
| Delta | **N49 — Les achats peuvent contrer une baisse générale** |
| Epsilon | **N08 — Réaction à la tendance d'une autre entreprise** ; cible A : **Alpha** |
| Zêta | **N47 — Comparaison des achats et d'une baisse récente** ; cible A : **Êta** |
| Êta | **N55 — Du volume aux détentions** ; cible A : **Thêta** |
| Thêta | **N43 — Réaction au cours le plus bas du marché** |

Les règles forment ici un réseau de signaux explicites : Alpha agrège les évolutions de Bêta et Gamma, Epsilon suit Alpha, Zêta compare ses achats à ceux d'Êta, et Êta suit d'abord les ordres de Thêta avant de dépendre de ses propres détentions. N30 et N32 créent deux formes de momentum, respectivement après une série de hausses et après une hausse marquée ; Delta apporte une possibilité de contre-tendance et Thêta une réaction au plus bas du marché. Le scénario encourage les joueurs à comparer les signaux et à arbitrer entre entreprises liées.

## Notes d'implémentation et d'équilibrage

- Les familles regroupent des règles de marché, de comparaison, de volume, de détention, de tendance, de seuil, de combinaison, de régime temporel, de niveau de cours et de quantité détenue.
- N01 à N71 sont intégrées au jeu ; chaque partie conserve une règle distincte par entreprise active.
- Toutes les règles ont au moins une issue haussière et une issue baissière ; certaines proposent aussi une issue neutre.
- Les règles dépendant des cours ou tendances passés sont influençables indirectement par les décisions des tours précédents. Les règles de volume et de détention réagissent directement aux ordres du tour.
- Les règles temporelles N51 à N57 gardent un impact possible des décisions des joueurs dans chacun de leurs deux régimes, y compris via l'absence d'ordres pour N53.
- Les règles N58 à N64 font varier leur réaction selon le niveau du cours et restent influençables par les ordres dans chaque zone ; N63 prévoit aussi un effet spécifique à l'absence d'ordres.
- Les règles N65 à N71 varient selon les détentions totales de l'entreprise ; leurs seuils s'adaptent au nombre de participants, au capital de départ et au nombre d'entreprises actives.
- Les parties enregistrent la version du jeu de règles afin que les anciennes parties ne soient pas reprises avec un moteur différent.

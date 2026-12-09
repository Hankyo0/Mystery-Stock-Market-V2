# Banque de nouvelles règles — classées par familles

La banque de 71 règles est intégrée au jeu. Chaque partie tire une règle distincte par entreprise active ; ses cibles et ses paramètres sont choisis au démarrage et restent fixes pendant la partie. Les règles N58 à N64 adaptent leurs effets au cours de l'entreprise, et les règles N65 à N71 au nombre d'actions détenues.

Les formulations présentées pour chaque règle ci-dessous correspondent aux textes condensés affichés pendant la partie.

## Conventions de lecture

- `[CIBLE PRINCIPALE]` désigne l'entreprise concernée par la règle. `[CIBLE A]` et `[CIBLE B]` désignent d'autres entreprises actives choisies au hasard, sans doublon dans la règle. Les cibles sont tirées au début de la partie et restent les mêmes jusqu'à la fin ; les lettres sont propres à chaque règle.
- Tout paramètre numérique entre crochets est tiré au hasard au début de chaque partie et reste fixe pendant celle-ci. Un même paramètre répété dans une règle garde la même valeur ; les paramètres d'une autre règle sont tirés séparément.
- `[TOUR_BASCULE]` est le tour où la règle adopte son second régime ; il est tiré en fonction du nombre total de tours de la partie.
- Les plages proposées ci-dessous couvrent les paramètres numériques de toutes les règles. Les valeurs sont tirées au hasard au début de la partie, selon le pas indiqué, et respectent les contraintes de chaque règle.
- Les montants exprimés en **€** sont des variations fixes du cours ; les variations en **%** s'appliquent au cours actuel.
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
- **Tendances :** `[NB_TOURS]` est tiré entre **2 et 3 tours** ; `[SEUIL_HAUSSE]` entre **8 et 12 %** ; `[SEUIL_BAISSE]` entre **10 et 20 €** ; `[SEUIL_AMPLITUDE]` entre **10 et 20 %**. Les seuils exprimés en **%** avancent par pas de **1 %**, ceux exprimés en **€** par pas de **10 €**.
- **Écart de marché :** `[SEUIL_MARCHE_HAUT]` et `[SEUIL_MARCHE_BAS]` sont tirés entre **1 et 3 %**, par pas de **1 %**. `[ECART_MIN_ENTREPRISES]` est tiré entre **1 et 2 entreprises** ; `[ECART_MIN_ACTIONS]` entre **1 et 3 actions**.
- **Ordres :** `[SEUIL_VENTES]` est tiré entre **2 et 4 actions**, `[SEUIL_VOLUME]` entre **3 et 7 actions**, `[SEUIL_ORDRES_NETS]` entre **4 et 7 actions**, `[SEUIL_ACHATS_MIN]` entre **1 et 3 actions**. `[MULTIPLICATEUR]` est tiré entre **1,5 et 2,5 fois**, par pas de **0,5**.
- **Comparaisons de cours :** `[SEUIL_ECART_COURS]` est tiré entre **5 et 20 %**, par pas de **1 %**.
- **Détentions :** `[SEUIL_VARIATION_DETENTIONS]` est tiré entre **3 et 5 actions**. Pour N24, N46 et N55, `[DETENTIONS_MIN]` est tiré entre **5 et 8 actions** et `[DETENTIONS_MAX]` entre **12 et 18 actions** ; pour N29, ils sont tirés entre **2 et 4 actions** et entre **8 et 14 actions** respectivement. Dans ces règles, le maximum dépasse le minimum d'au moins **5 actions**. Pour N65 à N71, les seuils s'adaptent à la taille de la partie : on calcule `R = max(1, plancher(nombre de participants (bots compris) × capital de départ par joueur / (100 € × nombre d'entreprises actives)))`. Le capital de départ par joueur est celui du jeu (**1 000 €** ou **1 500 €**) et le cours de départ est **100 €** ; `R` estime donc la détention moyenne possible par entreprise si le capital était réparti également. `[DETENTIONS_MIN]` est tiré entre `max(1, plafond(R / 2))` et `R`. Pour N65 à N70, la borne basse de `[DETENTIONS_MAX]` est `max([DETENTIONS_MIN] + 1, plafond(1,25 × R))` et sa borne haute est `max(borne basse, plancher(1,75 × R))`. Par exemple, `R` vaut **2, 5, 15 et 28** pour **1, 2, 6 et 15 participants** respectivement ; même en solo, la borne haute reste atteignable avec le capital de départ, et les seuils augmentent avec le nombre de joueurs. `[SEUIL_DETENTIONS_BASSES]` est tiré entre **1 et 2 actions**. `[SEUIL_POSITION_NETTE]` est tiré entre **-2 et 2 actions** si la vente à découvert est autorisée, et entre **0 et 2 actions** sinon, afin que les deux issues restent atteignables.
- **Cours :** `[SEUIL_COURS_BAS]` est tiré entre **150 et 250 €**, `[SEUIL_COURS_HAUT]` entre **400 et 600 €**, et `[SEUIL_FRANCHISSEMENT]` entre **200 et 400 €**, par pas de **10 €**. Pour N39, `[COURS_MIN]` est tiré entre **100 et 200 €** et `[COURS_MAX]` entre **200 et 400 €**, par pas de **10 €**, avec un écart minimal de **10 €** entre les deux.
- **Régimes temporels :** `[TOUR_BASCULE]` est un entier compris entre `max(3, plafond(25 % du nombre total de tours))` et `min(nombre total de tours - 2, plancher(60 % du nombre total de tours))`. Cela laisse au moins deux tours avant et après le changement ; pour les parties de **12, 24 et 48 tours**, les plages sont respectivement **3–7**, **6–14** et **12–28**.

## Famille 1 — Largeur et direction du marché (7 règles)

### N01 — [CIBLE PRINCIPALE]
Si une majorité stricte des entreprises actives a progressé au tour précédent, le cours augmente de **[TAUX_HAUSSE]** %. Si une majorité stricte des entreprises actives a baissé, il diminue de **[TAUX_BAISSE]** % ; sinon, il reste stable.

### N02 — [CIBLE PRINCIPALE]
Si l'indice du marché était positif au tour précédent, le cours augmente de **[TAUX_HAUSSE]** % ; sinon, il diminue de **[TAUX_BAISSE]** %.

### N03 — [CIBLE PRINCIPALE]
Si les entreprises en hausse étaient au moins aussi nombreuses que celles en baisse au tour précédent, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N04 — [CIBLE PRINCIPALE]
Si le nombre d'entreprises en hausse dépasse celui des entreprises en baisse d'au moins **[ECART_MIN_ENTREPRISES]**, le cours augmente de **[MONTANT_HAUSSE]** €. Si l'écart inverse atteint ce seuil, il diminue de **[MONTANT_BAISSE]** € ; sinon, il reste stable.

### N05 — [CIBLE PRINCIPALE]
Si la variation moyenne du marché au tour précédent dépasse **[SEUIL_MARCHE_HAUT]** % à la hausse, le cours augmente de **[TAUX_HAUSSE]** % ; si elle baisse de plus de **[SEUIL_MARCHE_BAS]** %, il diminue de **[TAUX_BAISSE]** % ; sinon, il reste stable.

### N06 — [CIBLE PRINCIPALE]
Si les achats totaux du marché dépassent les ventes, le cours augmente de **[TAUX_HAUSSE]** %. Si les ventes dépassent les achats, il diminue de **[TAUX_BAISSE]** % ; à égalité, il reste stable.

### N07 — [CIBLE PRINCIPALE]
Si l'indice du marché dépasse sa moyenne des **[NB_TOURS]** derniers tours, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

## Famille 2 — Comparaisons entre entreprises (7 règles)

### N08 — [CIBLE PRINCIPALE]
Si le cours de [CIBLE A] a progressé au tour précédent, celui de l'entreprise augmente de **[TAUX_HAUSSE]** % ; sinon, il diminue de **[TAUX_BAISSE]** %.

### N09 — [CIBLE PRINCIPALE]
Si les achats de l'entreprise dépassent ceux de [CIBLE A], son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N10 — [CIBLE PRINCIPALE]
Si les ventes de l'entreprise sont inférieures à celles de [CIBLE A], son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N11 — [CIBLE PRINCIPALE]
Si sa variation en pourcentage au tour précédent dépasse celle de [CIBLE A], son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N12 — [CIBLE PRINCIPALE]
Si son cours dépasse celui de [CIBLE A] d'au moins **[SEUIL_ECART_COURS]** %, il augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N13 — [CIBLE PRINCIPALE]
Si [CIBLE A] a baissé et [CIBLE B] a progressé au tour précédent, le cours augmente de **[TAUX_HAUSSE]** % ; sinon, il diminue de **[TAUX_BAISSE]** %.

### N14 — [CIBLE PRINCIPALE]
Si la moyenne des variations de [CIBLE A] et [CIBLE B] était positive au tour précédent, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

## Famille 3 — Volumes d'ordres et absence d'activité (8 règles)

### N15 — [CIBLE PRINCIPALE]
Si les achats de l'entreprise dépassent ses ventes pendant le tour, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N16 — [CIBLE PRINCIPALE]
Si personne n'achète d'actions de l'entreprise pendant le tour, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N17 — [CIBLE PRINCIPALE]
Si au moins **[SEUIL_VENTES]** actions de l'entreprise sont vendues pendant le tour, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N18 — [CIBLE PRINCIPALE]
Pour chaque action achetée au-delà des ventes, le cours augmente de **[MONTANT_PAR_ACTION]** € ; pour chaque action vendue au-delà des achats, il baisse d'autant. À l'équilibre, il reste stable.

### N19 — [CIBLE PRINCIPALE]
Si les achats et ventes d'actions de l'entreprise totalisent au moins **[SEUIL_VOLUME]** actions pendant le tour, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N20 — [CIBLE PRINCIPALE]
Si les achats de l'entreprise dépassent la moyenne des achats par entreprise active d'au moins **[ECART_MIN_ACTIONS]**, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N21 — [CIBLE PRINCIPALE]
Si les achats de l'entreprise atteignent au moins le seuil de **[SEUIL_ACHATS_MIN]** et que les achats totaux du marché atteignent au moins **[MULTIPLICATEUR]** fois les ventes totales, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N22 — [CIBLE PRINCIPALE]
Si aucun ordre n'est passé sur l'action pendant le tour, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

## Famille 4 — Détentions et évolution des portefeuilles (7 règles)

### N23 — [CIBLE PRINCIPALE]
Chaque action ajoutée aux détentions totales de l'entreprise pendant le tour fait baisser son cours de **[MONTANT_PAR_ACTION]** € ; chaque action retirée le fait monter d'autant. Sans variation, le cours reste stable.

### N24 — [CIBLE PRINCIPALE]
Si les joueurs détiennent au total entre **[DETENTIONS_MIN]** et **[DETENTIONS_MAX]** actions après leurs ordres, bornes incluses, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N25 — [CIBLE PRINCIPALE]
Si les détentions nettes totales augmentent d'au moins **[SEUIL_VARIATION_DETENTIONS]** actions, le cours baisse de **[MONTANT_PAR_ACTION]** € par action ajoutée. Si elles diminuent d'au moins **[SEUIL_VARIATION_DETENTIONS]** actions, il augmente du même montant par action retirée. Sinon, il baisse de **[MONTANT_BAISSE]** €.

### N26 — [CIBLE PRINCIPALE]
Si les détentions nettes totales sont sous le seuil de **[SEUIL_DETENTIONS_BASSES]**, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N27 — [CIBLE PRINCIPALE]
Si la somme des positions nettes de tous les joueurs sur cette action atteint exactement **[SEUIL_POSITION_NETTE]** après les ordres, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N28 — [CIBLE PRINCIPALE]
Si les détentions nettes totales diminuent pendant le tour, le cours augmente de **[MONTANT_PAR_ACTION]** € par action retirée ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N29 — [CIBLE PRINCIPALE]
Si les détentions totales sont entre **[DETENTIONS_MIN]** et **[DETENTIONS_MAX]** actions après les ordres, bornes incluses, et ont augmenté pendant le tour, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

## Famille 5 — Tendances, séries et retournements (7 règles)

### N30 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Si le cours a augmenté à chacun des **[NB_TOURS]** tours précédents, la variation passe à **[MONTANT_RENFORCE]** € dans le sens des ordres. À égalité, le cours reste stable.

### N31 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Après une baisse au tour précédent, la variation passe à **[MONTANT_RENFORCE]** € dans le sens des ordres. À égalité, le cours reste stable.

### N32 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Après une hausse d'au moins **[SEUIL_HAUSSE]** % au tour précédent, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N33 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Après une baisse d'au moins **[SEUIL_BAISSE]** € au tour précédent, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N34 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Si le cours a augmenté à chacun des **[NB_TOURS]** tours précédents ou baissé à chacun d'eux, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N35 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Si la hausse ou la baisse précédente dépasse **[SEUIL_AMPLITUDE]** %, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N36 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Si le cours a baissé au tour d'avant puis rebondi au tour précédent, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

## Famille 6 — Niveaux de cours et zones de prix (7 règles)

### N37 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Sous **[SEUIL_COURS_BAS]** €, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N38 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Au-dessus de **[SEUIL_COURS_HAUT]** €, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N39 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Entre **[COURS_MIN]** et **[COURS_MAX]** €, limites comprises, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N40 — [CIBLE PRINCIPALE]
Si son cours est inférieur à la moyenne des cours du marché, il augmente de **[TAUX_HAUSSE]** % ; sinon, il diminue de **[TAUX_BAISSE]** %.

### N41 — [CIBLE PRINCIPALE]
Si son cours actuel dépasse celui de [CIBLE A] d'au moins **[SEUIL_ECART_COURS]** %, il diminue de **[MONTANT_BAISSE]** € ; sinon, il augmente de **[MONTANT_HAUSSE]** €.

### N42 — [CIBLE PRINCIPALE]
Si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. Si le cours a franchi **[SEUIL_FRANCHISSEMENT]** € à la hausse au tour précédent, la variation passe à **[MONTANT_RENFORCE]** €. À égalité, le cours reste stable.

### N43 — [CIBLE PRINCIPALE]
Si son cours actuel est le plus bas du marché, il augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

## Famille 7 — Conditions combinées (7 règles)

### N44 — [CIBLE PRINCIPALE]
Si aucune action de l'entreprise n'est achetée pendant le tour et que la majorité du marché a progressé au tour précédent, son cours augmente de **[TAUX_HAUSSE]** % ; sinon, il diminue de **[TAUX_BAISSE]** %.

### N45 — [CIBLE PRINCIPALE]
Si les achats de l'entreprise dépassent ceux de [CIBLE A] et que cette dernière a baissé au tour précédent, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N46 — [CIBLE PRINCIPALE]
Si aucune action n'est vendue et que les détentions totales sont entre **[DETENTIONS_MIN]** et **[DETENTIONS_MAX]** actions incluses, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N47 — [CIBLE PRINCIPALE]
Si les achats de [CIBLE A] dépassent ceux de l'entreprise et que le cours de l'entreprise a baissé au tour précédent, il augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N48 — [CIBLE PRINCIPALE]
Si [CIBLE A] a baissé au tour précédent et que personne n'a vendu d'actions de [CIBLE PRINCIPALE] pendant le tour, le cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N49 — [CIBLE PRINCIPALE]
Si la majorité des entreprises du marché a baissé au tour précédent et que les achats de l'entreprise dépassent ses ventes, son cours augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

### N50 — [CIBLE PRINCIPALE]
Si ses détentions totales diminuent pendant le tour et que son cours a progressé au tour précédent, il augmente de **[MONTANT_HAUSSE]** € ; sinon, il diminue de **[MONTANT_BAISSE]** €.

## Famille 8 — Régimes évolutifs au cours de la partie (7 règles)

Les règles de cette famille changent de condition ou de réaction au tour `[TOUR_BASCULE]`. Dans chaque régime, les ordres des joueurs peuvent conduire à une hausse comme à une baisse ; certaines règles font aussi varier le cours en cas d'inaction.

### N51 — Inversion de l'effet des ordres
Avant le tour **[TOUR_BASCULE]**, si les achats dépassent les ventes, le cours augmente de **[MONTANT_BASE]** € ; si les ventes les dépassent, il baisse d'autant. À partir de ce tour, les achats le font baisser de **[MONTANT_RENFORCE]** € et les ventes le font monter d'autant ; à l'équilibre, il reste stable.

### N52 — Seuil d'ordres évolutif
Avant le tour **[TOUR_BASCULE]**, un écart d'au moins **[SEUIL_ORDRES_NETS]** actions entre achats et ventes fait varier le cours de **[MONTANT_BASE]** € dans le sens des ordres. À partir de ce tour, le seuil d'écart passe à **[SEUIL_ACHATS_MIN]** et la variation atteint **[MONTANT_RENFORCE]** €. Sous le seuil applicable, le cours reste stable.

### N53 — L'inaction devient pénalisante
Avant le tour **[TOUR_BASCULE]**, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant ; à l'équilibre, il reste stable. À partir de ce tour, ces effets se poursuivent, mais l'absence totale d'ordres fait baisser le cours de **[MONTANT_RENFORCE]** €.

### N54 — Passage des € aux %
Avant le tour **[TOUR_BASCULE]**, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. À partir de ce tour, les achats font monter le cours de **[TAUX_HAUSSE]** % de sa valeur actuelle et les ventes le font baisser de **[TAUX_BAISSE]** % de cette valeur ; à l'équilibre, il reste stable.

### N55 — Du volume aux détentions
Avant le tour **[TOUR_BASCULE]**, le cours varie de **[MONTANT_BASE]** € dans le sens des ordres de [CIBLE A] ; à l'équilibre, il reste stable. Ensuite, si les joueurs détiennent entre **[DETENTIONS_MIN]** et **[DETENTIONS_MAX]** actions de l'entreprise après les ordres, limites comprises, le cours augmente de **[MONTANT_RENFORCE]** € ; sinon, il baisse de **[MONTANT_BASE]** €.

### N56 — La tendance se retourne
Avant le tour **[TOUR_BASCULE]**, si [CIBLE A] a progressé au tour précédent, le cours augmente de **[MONTANT_BASE]** € ; si elle a baissé, il diminue d'autant. À partir de ce tour, une hausse de [CIBLE A] fait baisser le cours de **[MONTANT_RENFORCE]** € et une baisse le fait monter d'autant. Si [CIBLE A] n'a pas varié, le cours reste stable.

### N57 — Du flux individuel au mouvement du marché
Avant le tour **[TOUR_BASCULE]**, le cours varie de **[MONTANT_BASE]** € dans le sens des ordres ; à l'équilibre, il reste stable. Ensuite, si une majorité stricte des entreprises actives reçoit plus d'achats que de ventes, le cours monte de **[MONTANT_RENFORCE]** € ; si elle reçoit plus de ventes que d'achats, il baisse d'autant. Sans majorité, il reste stable.

## Famille 9 — Réactions au niveau du cours (7 règles proposées)

Le régime de chaque règle dépend du cours actuel de [CIBLE PRINCIPALE]. Les seuils restent fixes pendant la partie, mais les joueurs peuvent faire passer le cours d'une zone à l'autre par leurs ordres. Dans chaque zone, les achats et les ventes peuvent entraîner une hausse ou une baisse ; certaines règles prévoient aussi une conséquence à l'inaction.

### N58 — Les ordres s'inversent au-dessus du seuil
Sous **[SEUIL_COURS_BAS]** €, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. À partir de ce seuil, les achats le font baisser de **[MONTANT_RENFORCE]** € et les ventes le font monter d'autant ; à l'équilibre, il reste stable.

### N59 — Une réaction plus forte aux cours élevés
Sous **[SEUIL_COURS_BAS]** €, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. À partir de ce seuil, ils gardent le même sens, mais la variation atteint **[MONTANT_RENFORCE]** € ; à l'équilibre, le cours reste stable.

### N60 — Des € aux % selon le cours
Sous **[SEUIL_COURS_BAS]** €, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. À partir de ce seuil, les achats font monter le cours de **[TAUX_HAUSSE]** % de sa valeur actuelle et les ventes le font baisser de **[TAUX_BAISSE]** % de cette valeur ; à l'équilibre, il reste stable.

### N61 — Un corridor de cours à effet inversé
Entre **[COURS_MIN]** et **[COURS_MAX]** € inclus, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. Hors de cette plage, les achats le font baisser de **[MONTANT_RENFORCE]** € et les ventes le font monter d'autant ; à l'équilibre, il reste stable.

### N62 — Le seuil d'ordres dépend du cours
Sous **[SEUIL_COURS_BAS]** €, tout déséquilibre net entre achats et ventes fait varier le cours de **[MONTANT_BASE]** € dans le sens des ordres. À partir de ce seuil, l'écart doit atteindre **[SEUIL_ORDRES_NETS]** actions pour produire une variation de **[MONTANT_RENFORCE]** € dans ce sens ; sinon, le cours reste stable.

### N63 — L'inaction dépend de la zone de prix
Sous **[SEUIL_COURS_BAS]** €, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant ; sans ordre, il monte de **[MONTANT_RENFORCE]** €. À partir du seuil, achats et ventes inversent leur effet, avec des variations de **[MONTANT_RENFORCE]** € ; sans ordre, le cours baisse d'autant. À l'équilibre avec des ordres, il reste stable.

### N64 — Le passage du seuil inverse l'influence d'une autre entreprise
Sous **[SEUIL_COURS_BAS]** €, si les achats de [CIBLE A] dépassent ses ventes, le cours de [CIBLE PRINCIPALE] augmente de **[MONTANT_BASE]** € ; si ses ventes les dépassent, il baisse d'autant. À partir de ce seuil, ses achats le font baisser de **[MONTANT_RENFORCE]** € et ses ventes le font monter d'autant ; à l'équilibre sur [CIBLE A], le cours reste stable.

## Famille 10 — Réactions au nombre d'actions détenues (7 règles proposées)

Dans cette famille, les détentions désignent le nombre total d'actions nettes de [CIBLE PRINCIPALE] détenues par l'ensemble des joueurs après leurs ordres du tour. Les achats et les ventes modifient ces détentions et peuvent donc faire basculer la règle entre ses régimes. Dans chaque régime, les joueurs peuvent provoquer une hausse ou une baisse du cours.

### N65 — L'effet des ordres s'inverse quand l'entreprise est détenue
Sous le seuil de détention totale de **[DETENTIONS_MIN]**, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. À partir de ce seuil, les achats le font baisser de **[MONTANT_RENFORCE]** € et les ventes le font monter d'autant ; à l'équilibre, il reste stable.

### N66 — Trois niveaux de détention
Sous le seuil de détention totale de **[DETENTIONS_MIN]**, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. Entre **[DETENTIONS_MIN]** et **[DETENTIONS_MAX]** actions incluses, ces variations atteignent **[MONTANT_RENFORCE]** €. Au-dessus de **[DETENTIONS_MAX]**, leur sens s'inverse ; à l'équilibre, le cours reste stable.

### N67 — Le franchissement d'un seuil fait bouger le cours
Si les détentions totales franchissent le seuil **[DETENTIONS_MIN]** à la hausse après les ordres, le cours augmente de **[MONTANT_RENFORCE]** € ; si elles le franchissent à la baisse, il diminue d'autant. Sinon, les achats et ventes font varier le cours de **[MONTANT_BASE]** € dans leur sens ; à l'équilibre, il reste stable.

### N68 — L'inaction dépend du portefeuille collectif
Sous le seuil de détention totale de **[DETENTIONS_MIN]**, l'absence d'ordres fait monter le cours de **[MONTANT_RENFORCE]** € ; sinon, il varie de **[MONTANT_BASE]** € dans le sens des ordres. À partir du seuil, l'absence d'ordres le fait baisser de **[MONTANT_RENFORCE]** € et les effets des ordres s'inversent ; à l'équilibre avec des ordres, il reste stable.

### N69 — Le cours réagit au changement des détentions
Si les détentions totales augmentent et atteignent au moins le seuil **[DETENTIONS_MIN]**, le cours monte de **[MONTANT_RENFORCE]** €. Si elles diminuent et passent sous ce seuil, il baisse d'autant. Sinon, les achats le font monter de **[MONTANT_BASE]** € et les ventes le font baisser d'autant ; à l'équilibre, il reste stable.

### N70 — La zone de détention change le sens du flux
Sous le seuil de détention totale de **[DETENTIONS_MAX]**, les achats font monter le cours de **[MONTANT_BASE]** € et les ventes le font baisser d'autant. À partir de ce seuil, les achats le font baisser de **[MONTANT_RENFORCE]** € et les ventes le font monter d'autant ; à l'équilibre, il reste stable.

### N71 — Les ordres pèsent davantage quand les détentions sont faibles
Sous le seuil de détention totale de **[DETENTIONS_MIN]**, les achats font monter le cours de **[MONTANT_RENFORCE]** € et les ventes le font baisser d'autant. À partir de ce seuil, les variations sont de **[MONTANT_BASE]** € dans le même sens ; à l'équilibre, le cours reste stable.

## Scénarios de partie à quatre entreprises

Chaque scénario attribue une règle différente à **Alpha, Bêta, Gamma et Delta**, les quatre premières entreprises actives. Les paramètres restent tirés dans les plages déjà définies et fixes pour la partie. Les cibles des règles qui en utilisent sont indiquées dans le scénario. Ces compositions sont disponibles dans le menu **Scénario** de l'accueil ; le choix **Aléatoire** conserve le tirage habituel des règles.

### 1 — Le dernier virage

| Entreprise | Règle |
|---|---|
| Alpha | **N51 — Inversion de l'effet des ordres** |
| Bêta | **N56 — La tendance de la cible A se retourne** ; cible A : **Alpha** |
| Gamma | **N60 — La réaction passe des € aux % selon le cours** |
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
| Gamma | **N54 — Passage des € aux %** |
| Delta | **N55 — Du volume aux détentions** ; cible A : **Epsilon** |
| Epsilon | **N67 — Le franchissement d'un seuil fait bouger le cours** |
| Zêta | **N60 — Des € aux % selon le cours** |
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

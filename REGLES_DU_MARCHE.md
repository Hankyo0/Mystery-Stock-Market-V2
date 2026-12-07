# Règles du marché — Mystery Stock Market V2

Ce document rassemble les 60 règles actuellement définies dans le jeu. Pour chacune, il indique l'indice présenté pendant la partie et la formulation affichée lors de la révélation finale.

Les montants sont présentés en euros. `[TARGET]` désigne une autre entreprise choisie pour la règle. Les seuils entre accolades dépendent du nombre de joueurs, bots inclus.

## Règles R01 à R24

### R01
- **Indice :** Gagne +20 € moins 10 € par achat sur elle.
- **Révélation :** +20 € - 10 € par achat.

### R02
- **Indice :** Perd -15 € plus 10 € par achat sur elle.
- **Révélation :** -15 € + 10 € par achat.

### R03
- **Indice :** Varie de +(Achats moins Ventes) x 10 €.
- **Révélation :** +(Achats - Ventes) x 10 €.

### R04
- **Indice :** Varie de +(Ventes moins Achats) x 10 €.
- **Révélation :** +(Ventes - Achats) x 10 €.

### R05
- **Indice :** Gagne +15 € s'il n'y a aucune vente sur elle, sinon perd -20 €.
- **Révélation :** +15 € si 0 vente, sinon -20 €.

### R06
- **Indice :** Gagne +20 € s'il n'y a aucun achat sur elle, sinon perd -15 €.
- **Révélation :** +20 € si 0 achat, sinon -15 €.

### R07
- **Indice :** Gagne +25 € s'il n'y a aucun ordre sur elle, sinon perd -10 €.
- **Révélation :** +25 € si 0 ordre, sinon -10 €.

### R08
- **Indice :** Gagne +20 € si le total de ses ordres atteint au moins `{N_MID}`, sinon perd -15 €.
- **Révélation :** +20 € si ordres >= `{N_MID}`, sinon -15 €.

### R09
- **Indice :** Gagne +20 € si ses achats dépassent strictement ses ventes, sinon perd -15 €.
- **Révélation :** +20 € si Achats > Ventes, sinon -15 €.

### R10
- **Indice :** Perd -25 € si elle reçoit `{N_MID}` achats ou plus, sinon gagne +15 €.
- **Révélation :** -25 € si Achats >= `{N_MID}`, sinon +15 €.

### R11
- **Indice :** Perd -25 € si elle subit `{N_MIN}` ventes ou plus, sinon gagne +15 €.
- **Révélation :** -25 € si Ventes >= `{N_MIN}`, sinon +15 €.

### R12
- **Indice :** Gagne +30 € si elle reçoit `{N_HIGH}` achats ou plus, sinon perd -10 €.
- **Révélation :** +30 € si Achats >= `{N_HIGH}`, sinon -10 €.

### R13
- **Indice :** Gagne +20 € si ses ventes dépassent strictement ses achats, sinon perd -15 €.
- **Révélation :** +20 € si Ventes > Achats, sinon -15 €.

### R14
- **Indice :** Perd -20 € si elle est vendue, sinon gagne +25 € au-dessus de 100 € et +10 € en dessous.
- **Révélation :** -20 € si vendue, sinon +25 € (>100) ou +10 €.

### R15
- **Indice :** Gagne +25 € si elle a enchaîné deux hausses ou n'a subi aucune vente, sinon perd -15 €.
- **Révélation :** +25 € après 2 hausses ou 0 vente, sinon -15 €.

### R16
- **Indice :** Gagne +30 € après deux baisses consécutives ou `{N_MID}` ventes, sinon perd -10 €.
- **Révélation :** +30 € après 2 baisses ou >= `{N_MID}` ventes, sinon -10 €.

### R17
- **Indice :** Inverse sa variation précédente : perd -15 € après une hausse, gagne +20 € après une baisse.
- **Révélation :** -15 € si variation précédente >= 0, sinon +20 €.

### R18
- **Indice :** Répète sa variation précédente jusqu'à 25 €, mais chute de -15 € si vendue et +15 € si achetée seule.
- **Révélation :** Répète variation (max 25 €), +/-15 € selon ordres.

### R19
- **Indice :** Perd -25 € si sa hausse précédente atteint +20 €, sinon gagne +15 €.
- **Révélation :** -25 € si var. préc. >= +20 €, sinon +15 €.

### R20
- **Indice :** Gagne +30 € si sa baisse précédente atteint -15 €, sinon perd -10 €.
- **Révélation :** +30 € si var. préc. <= -15 €, sinon -10 €.

### R21
- **Indice :** Gagne +20 € si achetée, mais chute de -60 € au-dessus de 160 €.
- **Révélation :** +20 € si Achats >= 1, -60 € si cours > 160 €.

### R22
- **Indice :** Gagne +15 € si achats >= ventes, mais recule de -50 € dès 140 €.
- **Révélation :** +15 € si Achats >= Ventes, -50 € si cours >= 140 €.

### R23
- **Indice :** Gagne +15 € sous 100 €, perd -15 € au-dessus (+10 € à 100 €).
- **Révélation :** Attirée par 100 € (+/- 15 €).

### R24
- **Indice :** Gagne +20 € sous 120 €, perd -20 € au-dessus (+5 € à 120 €).
- **Révélation :** Attirée par 120 € (+/- 20 €).

## Règles R25 à R60

### R25
- **Indice :** Gagne +35 € sous 80 €, sinon perd -10 €.
- **Révélation :** +35 € si cours < 80 €, sinon -10 €.

### R26
- **Indice :** Gagne +15 € jusqu'à 150 €, sinon perd -25 €.
- **Révélation :** +15 € si cours <= 150 €, sinon -25 €.

### R27
- **Indice :** Perd -10 € entre 90 € et 110 €, sinon gagne +25 €.
- **Révélation :** -10 € si 90..110 €, sinon +25 €.

### R28
- **Indice :** Gagne +30 € jusqu'à 70 €, sinon perd -15 €.
- **Révélation :** +30 € si cours <= 70 €, sinon -15 €.

### R29
- **Indice :** Gagne +15 € sous la moyenne du marché, sinon perd -15 €.
- **Révélation :** +15 € si cours < moyenne, sinon -15 €.

### R30
- **Indice :** Gagne +15 € au-dessus de la moyenne du marché, sinon perd -15 €.
- **Révélation :** +15 € si cours > moyenne, sinon -15 €.

### R31
- **Indice :** Gagne +20 € aux tours impairs, perd -15 € aux tours pairs.
- **Révélation :** +20 € tours impairs, -15 € tours pairs.

### R32
- **Indice :** Gagne +25 € aux tours pairs, perd -15 € aux tours impairs.
- **Révélation :** +25 € tours pairs, -15 € tours impairs.

### R33
- **Indice :** Gagne +35 € tous les 3 tours, sinon perd -10 €.
- **Révélation :** +35 € tours multiples de 3, sinon -10 €.

### R34
- **Indice :** Perd -10 € les 6 premiers tours, puis gagne +20 €.
- **Révélation :** Perd -10 € (T1..T6), +20 € ensuite.

### R35
- **Indice :** Gagne +20 € les 12 premiers tours, puis perd -10 €.
- **Révélation :** +20 € (T1..T12), -10 € ensuite.

### R36
- **Indice :** Gagne +2 € par numéro de tour si achetée, sinon perd -15 €.
- **Révélation :** +(2 € x Tour) si Achats >= 1, sinon -15 €.

### R37
- **Indice :** Gagne +(30 € moins numéro de tour) si achats >= ventes, sinon perd -15 €.
- **Révélation :** +(30 - Tour) si Achats >= Ventes, sinon -15 €.

### R38
- **Indice :** Gagne +20 € si sa variation précédente est inférieure à +10 €, sinon perd -15 €.
- **Révélation :** +20 € si var. préc. < +10 €, sinon -15 €.

### R39
- **Indice :** Perd -25 € si elle est la plus achetée du tour, sinon gagne +15 €.
- **Révélation :** -25 € si Achats max du marché, sinon +15 €.

### R40
- **Indice :** Gagne +25 € si elle est la moins achetée du tour, sinon perd -10 €.
- **Révélation :** +25 € si Achats min du marché, sinon -10 €.

### R41
- **Indice :** Perd -25 € si elle est la plus vendue du tour, sinon gagne +15 €.
- **Révélation :** -25 € si Ventes max du marché, sinon +15 €.

### R42
- **Indice :** Gagne +20 € si elle est la moins vendue du tour, sinon perd -10 €.
- **Révélation :** +20 € si Ventes min du marché, sinon -10 €.

### R43
- **Indice :** Gagne +(105 € moins le prix minimum du marché).
- **Révélation :** +(105 € - prix min du marché).

### R44
- **Indice :** Perd -20 € si une action dépasse 130 €, sinon gagne +15 €.
- **Révélation :** -20 € si prix max > 130 €, sinon +15 €.

### R45
- **Indice :** Gagne +20 € si le marché global a baissé au tour précédent, sinon perd -10 €.
- **Révélation :** +20 € si somme var. préc. < 0, sinon -10 €.

### R46
- **Indice :** Gagne +20 € si le marché global a monté au tour précédent, sinon perd -10 €.
- **Révélation :** +20 € si somme var. préc. > 0, sinon -10 €.

### R47
- **Indice :** Perd -25 € si elle est l'action la plus chère du marché, sinon gagne +10 €.
- **Révélation :** -25 € si prix max du marché, sinon +10 €.

### R48
- **Indice :** Gagne +20 € si le total des ordres du marché atteint au moins `{N_MKT}`, sinon perd -15 €.
- **Révélation :** +20 € si ordres marché >= `{N_MKT}`, sinon -15 €.

### R49
- **Indice :** Gagne +20 € si elle n'est pas l'action la moins chère, sinon perd -15 €.
- **Révélation :** +20 € si cours > prix min, sinon -15 €.

### R50
- **Indice :** Copie exactement la variation de `[TARGET]` au tour précédent.
- **Révélation :** Copie var. préc. de `[TARGET]` (+10 € si 0).

### R51
- **Indice :** Applique l'opposé de la variation de `[TARGET]` au tour précédent.
- **Révélation :** Applique -1 x var. préc. de `[TARGET]`.

### R52
- **Indice :** Gagne +20 € si `[TARGET]` a baissé au tour précédent, sinon perd -15 €.
- **Révélation :** +20 € si var. préc. `[TARGET]` < 0, sinon -15 €.

### R53
- **Indice :** Gagne +20 € si son cours dépasse celui de `[TARGET]`, sinon perd -15 €.
- **Révélation :** +20 € si cours > cours `[TARGET]`, sinon -15 €.

### R54
- **Indice :** Gagne +20 € si son cours est inférieur à celui de `[TARGET]`, sinon perd -15 €.
- **Révélation :** +20 € si cours < cours `[TARGET]`, sinon -15 €.

### R55
- **Indice :** Gagne +25 € si plus de la moitié des entreprises ont monté au tour précédent, perd -15 € si plus de la moitié ont baissé.
- **Révélation :** +25 € si majorité hausses, -15 € si majorité baisses, sinon 0 €.

### R56
- **Indice :** Gagne +20 € si `[TARGET]` a monté au tour précédent, sinon perd -15 €.
- **Révélation :** +20 € si var. préc. `[TARGET]` > 0, sinon -15 €.

### R57
- **Indice :** Varie de -2 € par action détenue au total par les joueurs, ou gagne +20 € si aucune n'est détenue.
- **Révélation :** -2 € x parts détenues, ou +20 € si 0 part.

### R58
- **Indice :** Gagne +25 € si son volume d'achats dépasse celui de `[TARGET]`, sinon perd -15 €.
- **Révélation :** +25 € si Achats > Achats `[TARGET]`, sinon -15 €.

### R59
- **Indice :** Gagne +25 € si son volume de ventes est inférieur à celui de `[TARGET]`, sinon perd -15 €.
- **Révélation :** +25 € si Ventes < Ventes `[TARGET]`, sinon -15 €.

### R60
- **Indice :** Gagne +25 € si le total des actions détenues par les joueurs est compris entre `{HOLD_LOW}` et `{HOLD_HIGH}`, sinon perd -15 €.
- **Révélation :** +25 € si parts détenues entre `{HOLD_LOW}` et `{HOLD_HIGH}`, sinon -15 €.

## Seuils variables

Les seuils sont calculés à partir du nombre total de participants `n` (joueurs humains et bots) :

- `{N_MIN}` = max(2, arrondi de `n × 0,4`)
- `{N_MID}` = max(3, arrondi de `n × 0,6`)
- `{N_HIGH}` = max(4, arrondi de `n × 0,8`)
- `{N_MKT}` = max(6, arrondi de `n × 1,5`)
- `{HOLD_LOW}` = max(4, arrondi de `n × 1,5`)
- `{HOLD_HIGH}` = max(12, arrondi de `n × 4,5`)

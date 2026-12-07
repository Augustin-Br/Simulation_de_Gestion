# Stratégie Mobilé Inc. — playbook réutilisable

Document de pilotage, à relire avant chaque tour et à mettre à jour après chaque échéance.
Toutes les valeurs sont mesurées sur `resultat_tour_entrainement.xls` (tour d'entraînement 1),
pas déduites du PDF du cas.

## 1. Modèle de demande calibré

La demande d'une équipe suit une forme multiplicative à élasticités constantes :

    demande = K × prix^(−e) × publicité^(a) × (1 + g)^fonctionnalités

| Marché | Élasticité prix (e) | Élasticité pub (a) | Gain par fonctionnalité (g) | R² | Erreur max |
|---|---|---|---|---|---|
| USA | **−2,64** | 0,156 | **+12,7 %** | 0,998 | 2,8 % |
| Asie | **−2,82** | 0,073 | **+29,7 %** | 0,994 | 3,1 % |
| Europe | **−1,65** | 0,171 | **+22,8 %** | 0,998 | 1,5 % |

Trois conséquences vérifiées :
- le prix domine tout ; la publicité est un levier secondaire (élasticité 0,07 à 0,17) ;
- une fonctionnalité est le levier le moins cher du jeu (6 USD/unité, jusqu'à +30 % de demande) ;
- l'Europe, contrairement à la description du cas, est le marché **le moins** élastique : on y tient
  un prix élevé. L'Asie est le plus élastique.

Recalibrage : à chaque tour, refaire la régression log-log sur l'export Excel
(`demande` et non `ventes`, pour éviter la censure par la capacité), puis vérifier que
l'erreur max reste < 5 %. Si un coefficient bouge de plus de 15 %, la structure du marché a changé.

## 2. Coûts et paramètres mesurés

| Poste | Valeur mesurée |
|---|---|
| Production interne Tech 1 | 77,6 USD (90 % d'utilisation) à 78,3 USD (100 %) |
| Sous-traitance | 86,9 USD (USA) · 106,7 USD (Asie) |
| Fonctionnalité | 6 USD/unité vendue |
| Fret + douane | USA→Asie 27 · USA→Europe 12 · Asie→Europe 8 · Asie→USA 22 |
| Stock | 5,00 USD/unité + 3,4 % de coût d'opportunité (~7,6 USD au total) |
| Licence 5 fonctionnalités Tech 1 | 275 000 k USD |
| Licence Tech 2 + 1 fonctionnalité | 265 000 k USD |
| Jours-homme | 250 par ingénieur et par tour |
| Tech 1 → +1 fonctionnalité | 24 394 j-h |
| Tech 2 (base) | 250 681 j-h · Tech 3 : 525 642 · Tech 4 : 1 901 482 |
| Coût employeur réel | ≈ 75 k USD/an par ingénieur (salaire saisi × 1,43) + formation + autres |
| Impôts | USA 35 % · Asie 15 % · Europe 31 % |
| Capacité | 550 k unités par usine ; 8 usines au départ, aux USA ; 1 tour de délai |
| Actions | 30 M ; cours initial 114,29 USD ; TSR = variation du cours + dividendes |

## 3. Grille du tour 1 (validée, à saisir)

| Page | Champ | Valeur |
|---|---|---|
| Demande | Croissance | USA 13 % · Asie 30 % · Europe 8 % |
| Demande | Part Tech 1 | USA 15,5 % · Asie 15,0 % · Europe 15,5 % |
| Production | USA ligne 1 | 100 % |
| Production | Sous-traitance | 1 000 k USA + 1 000 k Asie |
| Investissements | Usines | +1 en Asie (2e au tour 2 si la demande confirme) |
| RH | Effectif / salaire / formation | 600 · 4 000 · 800 |
| R&D | Licences | aucune |
| R&D | Répartition | Tech 1 : 24 394 j-h · Tech 2 : 125 606 j-h |
| Marketing | Prix | 260 USD · 1 900 RMB · 185 EUR |
| Marketing | Publicité | 13 000 · 8 000 · 11 000 |
| Marketing | Fonctionnalités | 2 partout |
| Logistique | Priorités (depuis USA) | 1. USA · 2. Europe · 3. Asie |
| Impôts | Coefficient | 1,0 |
| Finance | Dette / actions / dividendes | 0 / 0 / 0 |

Résultat attendu : CA ~1,62 Md, EBITDA ~797 M, résultat net ~469 M, EPS ~15,6.

## 4. Règles de décision, dans l'ordre d'exécution

1. **Conditions de marché** : noter la croissance, les tarifs, la fiscalité, le change. Comparer à
   la croissance observée la veille (demande, pas ventes).
2. **Prix** : prix optimal théorique = coût marginal livré × e/(e−1) ; en pratique, viser la
   demande ≈ capacité. Ne jamais être le plus cher du marché. Après une hausse générale, suivre.
3. **Capacité** : produire au maximum (100 % + 1 000 k + 1 000 k de sous-traitance). L'asymétrie
   est de 1 contre 20 : une unité invendue coûte 7,6 USD, une vente perdue 124 à 170 USD.
4. **Fonctionnalités** : dès qu'elles sont disponibles, 3 à 4 en Asie, 3 en Europe, 2 aux USA.
   Priorité à l'Asie (+29,7 % par fonctionnalité).
5. **R&D** : interne par défaut (24 394 j-h = 7,7 M contre 55 M par fonctionnalité en licence).
   Licence seulement si la disponibilité immédiate change le résultat du tour.
6. **Usines** : n'ajouter une usine que si la demande prévue dépasse la capacité de plus de 300 k.
   Une usine asiatique économise 27 USD/unité sur les ventes asiatiques.
7. **Finance** : dette long terme pour les capex ; jamais de découvert court terme (8 %) ;
   dividende seulement quand le cash dépasse 300 M et que les capex sont derrière.
8. **Fiscalité** : coefficient de transfert à 1,0 (Asie 15 % < Europe 31 % < USA 35 %).
   Un coefficient élevé rapatrie le bénéfice vers la zone la plus taxée.

## 5. Protocole d'évaluation après chaque tour

Extraire de l'export Excel, pour nous et pour les 3 premiers :
- prix, fonctionnalités, publicité, ventes, demande, part — par marché ;
- coût unitaire réel et taux d'utilisation ;
- EBITDA, résultat net, EPS, cours, TSR, notation et taux d'intérêt ;
- demande non servie par zone et stock final.

Puis, dans cet ordre :
1. Recalculer l'élasticité et vérifier le modèle (erreur < 5 %).
2. Expliquer l'écart entre le prévisionnel et le réel, ligne par ligne.
3. Identifier le marché où notre marge unitaire est la plus faible et celui où notre part baisse.
4. Décider : prix (± 5 à 10 USD), fonctionnalités, capacité, embauche, dividende.
5. Consigner les chiffres dans ce fichier et committer.

## 6. Décisions rejetées, avec la raison chiffrée

| Décision | Raison du rejet |
|---|---|
| Acheter 5 fonctionnalités (275 M) + Tech 2 (265 M) | 540 M = 2 ans d'EBITDA ; a produit −231 M et une notation CCC |
| Développer Tech 3 et Tech 4 en interne | 525 642 et 1 901 482 j-h : hors délai sur 7 tours (3,5 et 12 tours à 150 k j-h) |
| Utiliser la page Achats / RSE | Inexistante dans notre session (vérifié sur toutes les captures) |
| Coefficient de prix de transfert à 2,0 | Rapatrie le bénéfice aux USA à 35 % au lieu de l'Asie à 15 % |
| Dividende au tour 1 | Le cash doit financer les usines ; le TSR vient d'abord de l'EPS |
| Réduire la production pour éviter le stock | Coût du stock 20 fois inférieur à la marge perdue |
| Vendre 7 fonctionnalités sans ligne de production dédiée | Erreur du tour d'essai : payer sans commercialiser |
| Prix le plus élevé du marché (220 EUR) | 3,6 % de part contre 11 à 21 % pour les concurrents à 165-200 EUR |

## 7. Signaux d'alerte

- Capacité agrégée de l'industrie > demande : la guerre des prix commence → baisser de 5 à 10 USD.
- Prix moyen du marché en baisse de plus de 5 % entre deux tours.
- Notre demande non servie > 0 : nous perdons des ventes rentables.
- Stock > 300 k : nos prix sont trop hauts ou notre estimation de part trop optimiste.
- Notation < A ou taux d'intérêt > 5 % : le levier est excessif, arrêter les capex.
- Écart prévision/réel > 10 % : le modèle de demande a bougé, recalibrer.

## 8. Journal des tours

| Tour | Décisions clés | EBITDA | RN | EPS | Cours | TSR | Leçon |
|---|---|---|---|---|---|---|---|
| Essai 1 | Licences 540 M, 90 % de capacité, Europe à 220 EUR | −23 | −231 | −7,7 | 119,3 | 4,4 % | Ne jamais licencier en lot ; saturer la capacité ; ne pas être le plus cher |
| 1 | Grille ci-dessus (§3) | ~797 (prévu) | ~469 (prévu) | ~15,6 | à mesurer | à mesurer | à compléter |

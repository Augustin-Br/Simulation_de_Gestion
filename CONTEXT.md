# Contexte du projet

> **Résumé exécutif (après le tour 1, 07/12/2026)** — 7 tours officiels, 8 équipes, critère de classement :
> **TSR** (cours + dividendes). Nous sommes **1ᵉʳ au TSR avec 77 %** : cours 202 USD (contre 114,29 au
> départ), résultat net 397 643 k USD, CA 1 603 205 k, capitaux propres 858 738 k, notation **AA-**,
> aucune dette court terme. La stratégie gagnante est **volume + cash** : prix bas, 100 % de capacité
> interne, 2 000 k sous-traités, 1 000 ingénieurs, pas de licence chère, fonctionnalités à 3-4.
> Il reste 6 tours. Prochaine bascule : **Tech 2** quand la couverture réseau atteint 30-50 % (tour 3).
> Détail du tour 1 et stratégies des 7 concurrents : `Historique/tour_01_notes.md`. Plan : `TASKS.md`.

## Objectif

Simulation de gestion Cesim « Global Challenge » — cas **Mobilé Inc.** (industrie du terminal mobile).
Le groupe pilote une entreprise de fabrication de téléphones mobiles en concurrence avec les autres
entreprises restructurées du secteur, sur une série de tours de décision (R&D, production, marketing,
finance, RH).

Sources : `Case description.pdf` (EN, 7 p.) et `Description du cas.pdf` (FR, 8 p.), versions du 01/12/2026,
extraites de sim.cesim.com (cas `gc_case_10`). Ce sont les deux langues du **même** cas — pas deux cas différents.

## Situation de départ (scénario)

- Le Department of Justice américain a fait remplacer les directions des grands fabricants après des
  années d'entente illégale : stagnation délibérée de la R&D, prix artificiellement élevés, résultats
  financiers et opérationnels artificiellement alignés entre concurrents.
- Le nouveau conseil d'administration de Mobilé Inc. nous mandate pour affronter les autres sociétés,
  elles aussi en restructuration.
- CA de l'exercice précédent : un peu plus de 1 milliard USD (EN) / environ 1 milliard USD (FR) —
  voir « Incohérences » ci-dessous.
- Rentabilité et trésorerie confortables grâce à la période de collusion, mais la concurrence accrue et
  l'évolution technologique rapide vont peser sur les deux.
- Cœur d'activité : R&D, production, marketing.

## Historique du secteur

| Année | Événement |
|---|---|
| 1981 | Premier réseau international de téléphonie mobile, NMT (Nordic Mobile Telephone) ; terminaux lourds et encombrants |
| Fin 1980s | Apparition des vrais téléphones portables ; début de l'industrie du mobile |
| 1er juil. 1991 | Premier appel GSM mondial (Premier ministre finlandais Harri Holkeri → maire d'Helsinki) |
| — | CDMA, équivalent américain du GSM, couvre un tiers des abonnés mondiaux |
| 2001 | FOMA, premier réseau 3G, lancé au Japon par NTT DoCoMo : voix + données, naissance des services mobiles |
| 2009 | La croissance du trafic data dépasse les capacités techniques → recherche de technologies optimisées data |
| — | Premiers réseaux 4G : Sprint (USA) et TeliaSonera (Scandinavie) |

## Activités et règles de gestion

### Production
- Production complexe, coûts élevés au lancement d'un nouveau modèle + cycles de vie courts → il faut
  réadapter vite la production pour minimiser les coûts unitaires.
- **Effet de courbe d'apprentissage** : le coût unitaire baisse avec le volume cumulé produit sur une
  technologie donnée. **Perdu si la production est sous-traitée.**
- Sous-traitance utile quand : (a) il faut de la capacité rapidement (une nouvelle usine interne n'est
  opérationnelle qu'avec un délai de construction), ou (b) le coût unitaire du sous-traitant est inférieur
  au coût interne.
- Site historique : Atlanta (GA). Nouvelles usines possibles en Asie. **Pas d'usine en Europe** (droit du
  travail rigide, coûts trop élevés) — l'Europe est uniquement un marché d'export.
- Des accords de sous-traitance existent déjà pour une partie de la production et de la R&D.

### RSE / Achats (fournisseurs de composants)
- Page Production / Achats : choix des fournisseurs de composants.
- Chaque fournisseur a une note (étoiles) sur deux critères : **éthique** (traitement des employés) et
  **développement durable** (respect de l'environnement), plus un prix composant différent.
- Le choix des fournisseurs influence l'image de l'entreprise → la demande.
- Possibilité d'acheter des **études indépendantes** sur l'évolution future des notes et des coûts des
  fournisseurs.

### Ventes et marketing
- Marchés : USA (domicile), Europe et Asie (export). Réseaux de distribution étendus récemment.
- Marketing = promotion de marque ; effet fort aux USA et en Europe, plus faible mais réel en Asie.
- Dépense marketing typique : **3–5 % du CA**.
- Transport vers l'export assuré par un transporteur indépendant, coût non maîtrisable ; coût logistique
  unitaire = fret + droits de douane. **Aucun coût logistique** si production et vente dans la même zone.

### R&D
- Choix entre **R&D interne** et **achat de licences**.
- Un programme = 1 technologie de base + jusqu'à **10 fonctionnalités** par technologie.
- Différence clé de disponibilité : R&D interne → disponible **au tour suivant** ; licence → disponible
  **immédiatement**.
- Coût R&D interne plus faible si investissement **progressif** plutôt qu'en une seule fois ; licence =
  paiement unique ; une technologie **vieillissante coûte moins cher**.
- Dépense R&D typique du secteur : **jusqu'à 10 % du CA**.
- **Les dépenses R&D ne sont pas immobilisées** : charges d'exploitation → forte volatilité possible du
  compte de résultat.

### Ressources humaines
- R&D interne réalisée par des ingénieurs salariés. **200 ingénieurs** au départ, affectables aux projets.
- Turnover historiquement très élevé (rotations de direction, stratégie peu lisible). Objectif réaliste :
  **10–12 %** de rotation.
- Il faudra à la fois retenir les ingénieurs clés et recruter massivement pour mener les projets internes.
- Attractivité employeur : niveau de salaires, budget formation, taux d'occupation élevé des ingénieurs.
- Productivité R&D améliorée par la **formation cumulée** et un **faible taux de démission**.

### Technologies et fonctionnalités
- Tous les fabricants produisent actuellement de la **Technologie 1**. De nouveaux réseaux arrivent → il
  faut lancer le développement des technologies suivantes dès maintenant, même si l'investissement est lourd.
- Chaque technologie exige **son propre réseau** : un téléphone Technologie 2 ne fonctionne pas sur une
  infrastructure Technologie 1.
- Avant de planifier la R&D : consulter les **prévisions de couverture réseau** (page « Demande ») pour
  savoir quand chaque technologie devient viable commercialement.
- Technologie de base très similaire entre concurrents → différenciation par les **fonctionnalités**
  (design, écran, processeur, applications…). Entre **1 et 10 fonctionnalités** par technologie ; effet
  variable selon le marché.

### Fiscalité internationale et prix de transfert
- Les centres de R&D sont rattachés aux usines ; les coûts R&D sont répartis au prorata du nombre d'usines.
  Exemple du cas : 10 usines USA + 2 Asie = 12 ; 200 mUSD de R&D → 10/12 aux USA, 2/12 à l'Asie.
- Prix de transfert : coefficient **entre 1 et 2** appliqué au coût variable unitaire de production.
  Utilisé finement, il permet d'exploiter les différences de taux d'impôt sur les sociétés entre zones.
- **Au minimum, l'utiliser pour absorber les pertes accumulées.**

### Finance
- Financement : cash-flow, émission d'actions (société cotée), emprunts bancaires court et long terme.
- Les actionnaires attendent dividendes et/ou plus-values.
- Historique : croissance rapide, dividendes faibles, forte hausse du cours ; le secteur a surperformé le
  Nasdaq Composite sur les deux derniers exercices.
- Récompense des investisseurs : dividendes ou **rachat d'actions**. Émissions et rachats valorisés au
  cours de début de tour.
- Taux d'intérêt des prêts dépend de la santé financière de l'entreprise. La **dette court terme** est un
  financement d'urgence, toujours plus chère que le long terme.
- **Transferts internes de trésorerie** entre zones possibles (rapatrier du cash d'Asie/Europe, ou financer
  des usines en Asie).

## Marchés

| Marché | Croissance attendue | Sensibilité aux fonctionnalités | Sensibilité au prix | Rôle du marketing |
|---|---|---|---|---|
| **USA** | 5–10 %/an au moins 2–3 ans ; pics possibles 15–20 %/an avec les nouvelles technos | Faible aujourd'hui (moins qu'en Europe) | n.d. | Fort |
| **Europe** | ~10 %/an, croissance régulière plusieurs années | **La plus forte** du secteur | n.d. | Fort |
| **Asie** | ~20 %/an actuellement, long terme incertain | Faible (marché polarisé : *high-spenders* vs *late adopters*) | **La plus forte** du secteur | Plus faible |

- USA : leadership high-tech moins net dans le sans-fil à cause de la multiplicité des technologies réseau.
- Asie : meilleur potentiel de croissance ; à terme la croissance poussera probablement à y implanter des usines.

## Défis / axes stratégiques identifiés

1. Suivre l'évolution technologique (investissements R&D continus et lourds) — le principal risque du cas.
2. Financer la croissance sans casser la trésorerie (R&D passée en charges).
3. Arbitrer interne vs licences vs sous-traitance (disponibilité immédiate vs courbe d'apprentissage).
4. Choisir les marchés prioritaires selon sensibilité fonctionnalités/prix/publicité.
5. Optimiser la fiscalité via prix de transfert et transferts internes entre zones.
6. Gérer le capital humain (turnover 10–12 %, formation, rétention) pour tenir les projets internes.

## Incohérences entre les deux versions (à vérifier dans l'interface Cesim)

- CA de l'exercice précédent : EN « a bit more than 1 billion », FR « environ 1 milliard » (intro FR :
  « ont dépassé le milliard ». Retenir « ~1,0–1,2 Md USD » et vérifier la valeur réelle en jeu.
- Débit des tests 5G : EN « 100 megabits per second » vs FR « plusieurs gigabits par seconde ». Sans impact
  sur les décisions.
- Europe : pas d'usine dans les deux versions (marché d'export uniquement).

## La plateforme Cesim Global Challenge — fonctionnement et implications

Sources de cette section (consultées le 07/12/2026) : guide officiel FR *Introduction à Cesim Global
Challenge* (cesim.com/hubfs/Guide books/FR/), présentation officielle GC v2.11, document *GC Valuation
Principles*, fiche pratique Suffolk University. Le cas joué est `gc_case_10` (Mobilé Inc.). Les paramètres
réels (nombre de tours, modules activés, critère de notation) sont fixés par l'instructeur : **à vérifier
dans `Manuels` et `Planning` avant le premier tour officiel**.

### Ce qu'est la plateforme, et ce que ça change pour nous

- Éditeur finlandais (Cesim Oy, Helsinki), 100 % web, aucun logiciel à installer, accessible depuis
  n'importe quel navigateur.
- Un « univers » regroupe **2 à 12 équipes de 1 à 8 membres**. Toutes démarrent dans une situation
  strictement identique (mêmes parts, mêmes profits) et affrontent **les mêmes conditions de marché**.
- **On joue contre les autres équipes, pas contre un ordinateur** : nos résultats dépendent de nos
  décisions *relatives* à celles des concurrents (« performance relative »). Une bonne décision isolée
  peut être mauvaise si tout le monde fait mieux.
- Chaque membre a son propre compte et peut préparer **plusieurs scénarios** ; la page
  `Liste des décisions` compare les colonnes, et seule la colonne **Équipe** est utilisée pour le calcul.
  D'où la règle : un membre désigné finalise et enregistre « Enregistrer en tant que décisions de l'équipe ».
- Forums d'équipe / d'univers / de session pour coordonner.

### Le rythme d'un tour

| Étape | Contenu |
|---|---|
| 0. Présentation + **tour(s) d'entraînement** | Résultats sans aucune influence : après l'entraînement, tout est remis à la situation initiale |
| 1. Stratégie et objectifs | Technologies à développer, marchés prioritaires, positionnement, capacité, financement |
| 2. Tours officiels (**5 à 12**, souvent 8) | Un tour = un exercice fiscal |
| 3. Analyse du parcours | Restitution finale |

Cycle interne de chaque tour : (1) lire les nouvelles `Conditions de marché` et analyser les résultats du
tour précédent → (2) planifier et saisir les décisions → (3) vérifier le `Prévisionnel financier` et
enregistrer → (4) à l'échéance, le système calcule les résultats de **toutes** les équipes.

- Cases **blanches** = décisions réellement utilisées ; cases **bleues** = estimations, utilisées seulement
  pour construire les budgets.
- **Aucune modification possible après l'échéance.** Sans enregistrement, le système reprend les décisions
  du tour précédent (ou les valeurs par défaut) — piège classique.

### Critère de performance : le retour cumulé aux actionnaires (TSR)

Le critère de référence est le **cumulative total shareholder return**, annualisé :

`[(cours final + dividendes cumulés par action) / cours initial]^(1/nb d'années) − 1`

- Il combine **cours de l'action + dividendes** (ex. : 10 → 12 avec 1 de dividende = 30 % sur l'année).
- L'instructeur peut choisir autre chose (parts de marché, bénéfices cumulés, croissance du CA, réputation
  ESG) — **à confirmer**. Mais le TSR est recommandé car il « punit » les décisions court-termistes :
  le cours incorpore les cash-flows futurs et le **risque** (risque de crédit, risque pays…), donc un
  endettement lourd ou un pari technologique risqué font monter le taux de rendement exigé et baisser la valeur.
- La valorisation s'appuie notamment sur des multiples **EV/EBITDA** et sur la capacité à dégager du cash
  durable. **Conséquence stratégique : couper la R&D ou la pub pour embellir le résultat net fait
  mécaniquement monter le RN et baisser le TSR.** Le score récompense la croissance rentable et durable,
  pas le profit comptable d'un tour.

### Où se trouve quoi

| Onglet / page | Usage |
|---|---|
| Accueil | Vue d'ensemble, échéances, messages, tâches |
| Décisions | `Tutoriel`, `Conditions de marché`, `Demande`, `Production` (+ `Stocks`, `Achats`), `RH`, `R&D`, `Marketing`, `Logistique`, `Impôts`, `Finance`, `Liste des décisions`, `Prévisionnel financier` |
| Résultats | Synthèse, rapports financiers, ratios, résultats par zone, production, coûts, RH, ESG, `Classement`, `Création de valeur` — export Excel possible |
| Planning | Dates limites des tours |
| Manuels | Manuel utilisateur, description du cas, documents de l'instructeur |
| Équipes / Forums | Composition, échanges |

### Les 8 mécaniques qui font le résultat

**1. La demande est calculée par le modèle de marché ; la page `Demande` ne sert qu'à budgéter.**
Sur la page `Demande`, la croissance et la part de marché sont des **estimations** (cases bleues) : elles
construisent le prévisionnel et le plan de production, elles ne fixent pas les ventes. Méthode de saisie
(pour le budget) : estimer la croissance totale du marché → répartir entre technologies → estimer notre part
**dans chaque technologie**, puis la convertir en part du marché total (Techno 1 = 60 % du marché, on vise
20 % de cette techno → saisir 60 % × 20 % = **12 %**).

**La vraie formule (vérifiée au tour 1)** : la plateforme calcule un **coefficient de demande** par équipe,
somme de cinq effets mesurés **par rapport à la moyenne du marché**, puis répartit la demande totale avec.
Capture de référence : `Captures_plateforme/effets-sur-la-demande-tech1.png`.

```
coefficient = effet prix + effet publicité + effet fonctionnalités
            + effet « promotion des technologies » + effet part de marché du tour précédent
```

Valeurs mesurées au tour 1 (Tech 1) : prix de −39 % (Ocre à 350 USD) à +35,5 % (Marine à 250) ;
publicité ±5 % ; **fonctionnalités : 2 = −11 %, 3 = +4,6 %, 4 = +17,4 %** ; promotion des technologies ±6 % ;
part de marché du tour précédent = 0 au tour 1, mais **elle compte à partir du tour 2** (effet cumulatif).
La somme des coefficients des 8 équipes fait **zéro** : c'est un jeu à somme nulle, on ne crée pas de
demande, on prend celle des autres. Conséquences : baisser le prix rapporte beaucoup, les fonctionnalités
sont un levier majeur et sous-estimé, et gagner une part de marché au tour N rapporte encore au tour N+1.

**2. La couverture réseau n'est pas une prévision de demande.**
Elle indique la part de la population réellement équipée par technologie, marché par marché. Hors
couverture, personne n'achète, même avec la meilleure offre. Les réseaux se déploient d'abord dans les
zones denses ; une techno nouvelle est jugée plus attractive à caractéristiques égales. Développer toutes
les technologies est trop coûteux : il faut **choisir une trajectoire**.

**2 bis. La pénurie se règle par les priorités de livraison, pas par la demande déclarée.**
Quand la demande dépasse le stock disponible, la plateforme sert les zones **dans l'ordre de nos priorités
de livraison**, jusqu'à épuisement. La zone servie en dernier perd ses ventes. Conséquence : la priorité doit
suivre la **marge nette par unité** (prix local converti − coût de production − transport), pas un ordre
historique. Au tour d'entraînement, nous avons servi l'Asie (105 USD de marge/unité) avant l'Europe
(205 USD) : 991 k de demande européenne non servie, ~100 M USD de marge perdus.

**3. La capacité est rigide et la production se décide avant de connaître la demande.**
- 2 zones de production (USA, Asie), 4 lignes au maximum, **4 technologies différentes productibles au
  plus** simultanément.
- Dans notre session : **8 usines au départ, toutes aux USA** (64 usines dans l'univers, soit 8 par équipe),
  **550 k unités de capacité chacune → 4 400 k unités**. Une usine supplémentaire coûte **140 000 k USD**
  aux USA et **160 000 k USD** en Asie, avec **mise en service au tour suivant** (paramètre de session, plus
  rapide que le délai de deux tours décrit dans le guide). Frais fixes par usine : 3 129 k USD (USA) /
  6 000 k USD (Asie). La revente d'une usine rapporte 84 000 k USD aux USA et **0 en Asie** : on ne
  récupère pas son investissement, mieux vaut ne pas surdimensionner.
- **Les stocks sont activés dans notre session** (contrairement au réglage par défaut du cas) : la
  production non vendue reste en stock, valorisée au coût, avec un **coût d'opportunité du capital de 9 %**
  et des **frais de gestion de 10 USD/unité aux USA et 7 USD en Asie**. La demande non servie est perdue.
  Conséquence : on ne produit plus « au plus près » de la demande, il faut arbitrer stock vs rupture, et
  surveiller la page `Stocks` (stocks prévisionnels, demande insatisfaite, arbitrage coût de stock vs marge
  perdue).
- Si les stocks étaient désactivés (autre paramétrage) : surproduction → production réduite d'office avec
  **pénalité de 5 à 10 %** ; sous-production → ventes perdues sans rattrapage.
- Coût unitaire fonction du taux d'utilisation : minimum vers **75–85 %** (multiplicateur ≈ 1,00) ; 1,045 à
  100 % ; 1,15 à 20 % comme à 120 %. **Minimiser le coût unitaire ne maximise pas forcément le profit** :
  il faut arbitrer avec le volume vendu et la marge.

**4. Courbe d'apprentissage : produire beaucoup et longtemps, dans la bonne zone.**
Le coût unitaire baisse avec la production **cumulée mondiale par technologie**, et la pente est plus
favorable en Asie (exemple du guide, à 10 000 unités : ≈ 49,5 USD aux USA contre ≈ 38 USD en Asie).
La sous-traitance **fait perdre cet effet** et exige d'immobiliser une ligne interne dédiée au produit
sous-traité ; ses volumes sont plafonnés par tour, avec des plafonds plus élevés pour les équipes qui y
recourent régulièrement.
Note de visio : les effets d'expérience **se transmettent entre les zones** de production (les ingénieurs
y sont envoyés). Cohérent avec un cumul mondial par technologie : l'écart USA/Asie joue sur le niveau et
la pente du coût, pas sur l'existence de l'effet.

**5. R&D : vitesse contre coût.**
- Interne : disponible **au tour suivant**, projet cumulable sur plusieurs tours, et **moins cher en
  investissement progressif** qu'en une seule fois.
- Licence : **disponibilité immédiate**, paiement unique, droits sans limite de durée ; le prix baisse à
  mesure que la technologie vieillit.
- Les deux se combinent (licence pour combler un retard, interne pour la suite). Si licence et interne
  visent le même tour, **la licence est traitée en premier**.
- Les dépenses R&D sont des **charges**, pas des immobilisations → forte volatilité du compte de résultat.

**6. Marketing : prix dominant, pub à trois niveaux, ciblage auto-réalisateur.**
La fonction de demande est continue (pas de seuil brutal). Le prix est le facteur principal et son
élasticité est toujours négative, avec une intensité différente par marché. La publicité se saisit par
produit ; la somme par zone = effort du marché, la somme totale = effort du groupe.
Le `Ciblage de la stratégie marketing` (équilibré / prix bas / fonctionnalités / visibilité / développement
durable / image) **amplifie l'effet correspondant et pénalise l'incohérence** : annoncer « prix bas » sans
prix compétitif coûte plus cher que rester « équilibré ».

**7. Logistique : des priorités à renseigner même sans pénurie annoncée.**
Si l'offre est suffisante, les livraisons sont organisées automatiquement au coût logistique le plus faible
(transport + douane). En cas de pénurie, l'ordre de livraison suit **nos priorités**, définies par
technologie et par zone de production. Les zones servies en dernier sont celles qui perdent des ventes.
Règle de bon sens : prioriser la meilleure marge nette après fret et droits de douane, et produire en Asie
pour l'Asie.

**8. Finance, impôts et trésorerie : la contrainte qui valide tout le reste.**
- Trésorerie minimale exigée : **2 M USD** (dans le guide). En cas de manque, le système contracte
  d'office un **emprunt court terme d'urgence**, plus cher que le long terme, remboursé automatiquement
  ensuite. Un découvert non anticipé est un signal de mauvaise planification.
- Dette long terme ajustable ; plus l'endettement monte, plus le taux exigé monte (effet de levier).
- **Dividendes et rachats d'actions** valorisés au cours de **début de tour** ; un rachat n'est possible
  qu'à hauteur des bénéfices non distribués. Décisions financières prises au niveau de la maison mère (USA).
- **Prêts internes** entre filiales pour rapatrier du cash ou financer une usine asiatique.
- **Prix de transfert** : coefficient **entre 1 et 2** appliqué au coût variable direct, qui fixe la marge
  de la filiale de production ; il déplace le bénéfice entre zones et exploite les écarts de taux d'impôt.
  Les pertes reportables sont prises en compte → **il y a toujours un intérêt à l'utiliser**.
- Les frais R&D sont répartis entre zones **au prorata du nombre d'usines** (ex. 10 USA + 2 Asie → 10/12
  et 2/12).

### Menus réellement disponibles (relevé sur les captures du 07/12/2026)

Barre de décisions : `Tutoriel` · `Conditions de marché` · `Demande` · `Production` (sous-onglets
`Planning`, `Stocks`, `Investissements`) · `RH` · `R&D` · `Marketing` (onglets USA / Asie / Europe) ·
`Logistique` · `Finance` · `Prévisionnel financier`.

- **Stocks : activés.** Page `Stocks` complète (stocks par techno et par zone, stocks prévisionnels,
  demande insatisfaite) + `Gestion des stocks` (valeur du stock, coût d'opportunité du capital, frais de
  gestion) + graphiques d'arbitrage « frais de gestion vs marges perdues sur ventes non réalisées ».
- **RH : activés.** `Effectifs et coûts` (personnel, départs volontaires, recrutements/licenciements,
  salaire mensuel, budget formation mensuel, jours-homme disponibles et alloués) + coûts détaillés.
- **Achats / RSE et ESG : pas de page visible** dans ces captures → très probablement désactivés chez nous
  (contrairement à ce que laissait penser la description du cas). À confirmer : si `Achats` n'apparaît pas
  dans la barre, la sélection de fournisseurs n'existe pas dans cette session.
- **Prix de transfert** : le tutoriel de la session le rattache à l'étape Logistique (« déterminer votre
  politique de prix de transfert afin d'optimiser le paiement des impôts ») ; non visible sur la capture
  (bas de page ou page `Impôts`) → **à localiser avant le tour 1**.
- Le `Prévisionnel financier` s'ouvre en haut à droite de chaque page et contient compte de résultat,
  bilan (Global / USA / Asie / Europe) et `Ratios`.

### État initial chiffré (tour 0, avant le tour 1)

Marchés — demande totale, notre part et prix par défaut :

| Marché | Demande totale (k unités) | Notre part | Prix par défaut | Publicité | Ventes dernier tour | Demande non servie |
|---|---|---|---|---|---|---|
| USA | 14 432 | 12,5 % | 280 USD | 5 580 k USD | 1 804 k | 0 |
| Asie | 8 048 | 12,5 % | 2 000 RMB | 16 000 k USD | 1 006 k | 0 |
| Europe | 16 312 | 12,5 % | 150 EUR | 7 600 k USD | 814 k | **1 225 k** |

- **8 équipes** par univers (12,5 % chacune) ; **8 usines par équipe**, 64 usines dans l'industrie, toutes
  aux USA, **0 en Asie**. Capacité de l'industrie ≈ 35 200 k unités pour une demande USA de 14 432 k →
  **surcapacité massive** : la croissance du marché et la prise de parts comptent plus que la course à la
  capacité.
- Prix saisis dans la **devise locale** (USD / RMB / EUR), pas en dollars.

Compte de résultat du dernier tour (k USD) : CA 929 339 ; coûts de production variables 448 167 ;
fonctionnalités 43 488 ; transport et tarifs 31 900 ; R&D 16 610 ; publicité 29 180 ; administration
86 668 ; **total 656 013** ; EBITDA 273 326 ; amortissements 144 000 ; EBIT 129 326 ; résultat financier
net **+40 288** (produit) ; RCAI 89 038 ; impôt 28 942 ; **résultat net 60 096**. Coût de production moyen
Tech 1 : **124 USD/unité** (448 167 / 3 624 k unités).

Structure financière : dette long terme 509 789 k USD ; trésorerie 109 587 k USD ; **30 millions d'actions**
(nominal 10 USD) ; **cours de l'action 114,29 USD** (prix d'émission et de rachat identiques) → capitalisation
≈ 3,43 Md USD. **C'est le point de départ du TSR** : tout se juge par rapport à ce cours et aux dividendes
versés ensuite.

Paramètres économiques relevés :

| Paramètre | Valeur |
|---|---|
| Fiscalité | USA 35 %, Asie 15 %, Europe 31 % |
| Taux d'intérêt du marché | long terme 4,0 % ; court terme USA 5,0 % / Asie 5,5 % / Europe 4,5 % |
| Taux effectifs (page Finance) | long terme 7,0 % ; court terme 8,0 % (prime de levier) |
| Coût du capital | 9,0 % |
| Trésorerie minimale | 2 000 k USD **par zone** (USA, Asie, Europe) |
| Change | 1 RMB = 0,1235 USD ; 1 EUR = 1,3968 USD (contre 1,4400 au tour précédent, soit −3 %) |
| Transport + douane par unité | USA→Asie **27** (15 + 12) ; USA→Europe **12** (9 + 3) ; Asie→USA 22 (15 + 7) ; Asie→Europe 8 (5 + 3) |
| Frais fixes d'administration | 35 000 k USD USA / 10 000 k Asie / 10 000 k Europe, + 6 000 k par usine |
| Coût d'une fonctionnalité | 6 USD/unité, toutes zones |
| Sous-traitance | 118,5 USD/unité aux USA, 145,5 en Asie ; **1 000 k unités max par zone et par tour** |

R&D et RH à l'état initial :

- **200 ingénieurs**, 250 jours-homme par employé et par an → **50 000 j-h disponibles par tour** ;
  salaire 4 000 USD/mois ; budget formation 300 USD/mois (contre 600 au tour précédent) ; rotation
  volontaire 7 % (moyenne du marché 7 %) ; **coût par jour-homme 317 USD** ; coûts RH du tour : salaires
  13 714 k, formation 720 k, autres coûts R&D 1 400 k, total 15 834 k.
- Coût d'un recrutement 4 k USD ; licenciement 12 / 15 / 20 k USD selon la tranche (10–20 %, 20–50 %, > 50 %).
- **Travail nécessaire pour développer** : +1 fonctionnalité sur Tech 1 = 24 394 j-h ; **Tech 2 de zéro =
  250 681 j-h** ; Tech 3 = 525 642 ; Tech 4 = 1 901 482. À 50 000 j-h/tour, Tech 2 demande ~5 tours et
  Tech 3 ~10 tours : **Tech 3 et Tech 4 sont hors de portée en 7 tours sans licences ni embauches massives**.
- Tech 1 est développée à 100 % avec **2 fonctionnalités** (3 possibles) ; Tech 2 est entamée (≈ 13 %,
  25 % au tour suivant).
- Couverture réseau : Tech 1 ≈ 75–100 % dès le tour 0 dans les trois zones ; Tech 2 démarre vers le tour 1–2
  et monte à ~80 % vers le tour 8 ; Tech 3 reste faible jusqu'au tour 5–6 ; Tech 4 n'arrive qu'en fin de jeu.

**Premier arbitrage chiffré, à vérifier** : produire aux USA et exporter en Asie revient à 79 + 27 = 106 USD
l'unité, soit exactement le coût de revient d'une unité produite en Asie (106 USD). L'usine asiatique coûte
20 000 k USD de plus à construire et 6 000 k de frais fixes contre 3 129 k. À court terme, **l'implantation
en Asie ne se justifie donc pas par le coût unitaire** : elle se justifie par la capacité disponible, la
pente de la courbe d'apprentissage asiatique et la protection contre de nouvelles hausses de droits de douane.


### Lire les résultats comme un diagnostic

Rapports disponibles : Synthèse, rapports financiers (compte de résultat et bilan consolidés, par zone,
flux de trésorerie de la maison mère), Ratios, Résultats par zone (demande, ventes, parts, performance
commerciale), Rapport de production, Rapport de coûts (rebuts, coûts de production et logistique, marges
par produit et marché), Rapport RH, Développement durable, plus `Classement` et `Création de valeur`.

Ratios à suivre : EBITDA/CA, EBIT/CA, marge nette (ROS), autonomie financière (fonds propres/total actif),
gearing ((dettes LT + CT − trésorerie)/fonds propres), ROCE (EBIT/(actif − passif courant)), ROE
(résultat/fonds propres moyens), BNPA, rendement du dividende, PER.

Méthode d'analyse en cas d'écart entre prévision et réel : comparer **réel / prévision / concurrents**, puis
chercher la cause dans l'ordre prix → publicité → technologie et fonctionnalités → couverture réseau →
capacité de production → image ESG → priorités de livraison.

### Procédure de tour (notre standard, à réutiliser tel quel)

1. Lire `Conditions de marché` + résultats du tour précédent (parts, prix concurrents, écarts expliqués).
2. Choisir les marchés et les technologies ; vérifier la **couverture réseau** par zone.
3. `Demande` : croissance totale × répartition techno × part visée = part du marché total à saisir.
4. `Production` : confronter capacité et demande ; arbitrer interne / sous-traitance ; viser 75–85 %
   d'utilisation ; lancer tout investissement de capacité **deux tours avant** le besoin.
5. `R&D` : calendrier techno aligné sur la couverture ; licence uniquement si le besoin est immédiat.
6. `Marketing` : fonctionnalités réellement disponibles, prix vs concurrence, pub cohérente avec le ciblage.
7. `Logistique` : renseigner les priorités de livraison, même sans pénurie prévue.
8. `Impôts` : coefficient de transfert entre 1 et 2, en tenant compte des pertes reportables.
9. `Finance` : prévisionnel, trésorerie > 2 M USD, éviter le découvert, dividendes seulement si le cash le permet.
10. **Enregistrer dans la colonne Équipe** avant l'échéance, par le responsable désigné du tour.

### Erreurs classiques à ne pas reproduire

- Confondre prévision de couverture réseau et prévision de demande.
- Saisir sa part par technologie au lieu de sa part du marché total.
- Surestimer la demande (pénalité 5–10 %) ou la sous-estimer (ventes perdues, aucun rattrapage).
- Commander une usine trop tard : deux tours de délai.
- Pousser la capacité à 100 % en croyant baisser les coûts (optimum 75–85 %).
- Sous-traiter systématiquement et perdre la courbe d'apprentissage.
- Acheter une licence pour une technologie qui n'aura pas de couverture réseau.
- Laisser prix ou publicité aux valeurs par défaut.
- Oublier d'enregistrer les décisions **d'équipe** (les décisions individuelles ne sont pas calculées).
- Optimiser le résultat net au lieu du TSR (couper R&D/pub → RN flatteur, cours sanctionné).
- Laisser les priorités de livraison vides et perdre les ventes des zones servies en dernier.
- Ne pas toucher aux prix de transfert alors que des pertes sont reportables.

## Paramètres et données de notre session

Sources : `Note_visio.md` (notes de la visio d'équipe), `Conditions_de_Marche.md`, `tutoriel.md`,
`Captures_plateforme/`. Ce sont des notes opérationnelles : à confirmer dans l'interface si un doute subsiste.

- **7 tours officiels** (et non 5 à 12 : c'est le paramétrage de l'instructeur).
- Un **tour d'essai** a été joué à midi le 07/12 pour observer la réaction du marché ; ses résultats ne
  comptent pas et la situation est remise à zéro avant le tour 1.
- Situation de départ : **usines uniquement aux USA** ; la production asiatique est à créer.
- **Cases bleues = estimations, jamais utilisées dans le calcul** (« le bleu c'est du fantasme ») : ne pas
  y mettre de décisions en croyant agir, et ne pas confondre avec les cases blanches.
- Effets d'expérience **transmis entre zones** (cf. mécanique n°4).
- Capacité : **8 usines de 550 k unités**, toutes aux USA, **1 seul tour de délai** pour une capacité
  additionnelle (paramètre de session, cf. état initial chiffré). La note de visio « ne pas investir dans
  plus de 3–4 usines par tour » se lit donc comme un garde-fou de prudence : à 140 000 k USD l'usine et
  avec une industrie déjà en surcapacité (35 200 k de capacité pour 14 432 k de demande aux USA), mieux
  vaut investir au rythme de la demande observée qu'anticiper large.

### Conditions de marché du tour en cours

- **Croissance de la demande annoncée** : Asie **25–30 %**, Europe **6–10 %**, USA **15–20 %** — nettement
  au-dessus des prévisions « moyennes » de la description du cas. Les consommateurs attendent une baisse
  des prix après la fin de l'entente.
- **Droits de douane USA → Asie : 12 USD/unité contre 7 USD** l'an dernier (+5). Avec 15 USD de fret,
  la livraison depuis les USA coûte **27 USD/unité**, soit ~11 % du prix de vente asiatique (2 000 RMB
  ≈ 247 USD). Coûts de production inchangés. Ordre de grandeur : USA 79 + 27 = 106 USD contre 106 USD
  produits en Asie → l'écart de coût est aujourd'hui nul (cf. arbitrage chiffré ci-dessus), mais il
  s'aggrave de 5 USD à chaque nouvelle hausse de tarif.
- **Fiscalité Europe : impôt sur les sociétés harmonisé à 31 %** dans toute l'UE ; crainte d'une hausse
  supplémentaire. L'euro est passé de **1,4400 à 1,3968 USD (−3 %)** sur le tour : les revenus européens
  rapportés en dollars baissent mécaniquement, et une poursuite de la baisse est annoncée.
- **Alerte produit sur la Technologie 2** : une étude de Tecno Analytics sur 100 utilisateurs européens et
  100 asiatiques conclut que la Tech 2 « rend les gens dingues » ; deux semaines après l'expérience,
  presque tous présentaient des symptômes de rejet (nausées, dépression, insomnie, perte d'appétit et de
  poids, migraines). À traiter comme un **risque de réputation/demande sur la Tech 2 en Europe et en Asie**
  au moment d'arbitrer licences, fonctionnalités et calendrier de lancement — et vérifier dans les
  `Conditions de marché` du tour suivant si l'événement est temporaire ou persistant.

## Tour d'entraînement 1 (07/12/2026, échéance 12:00) — décisions et verdict

Sources : `Tour_0/` — 11 captures du 07/12 entre 11:30:34 et 11:31:57 (brouillons individuels) et
`Tour_0/tour_0_Augustin.png` (colonne `Vert`, décision d'équipe enregistrée). Détail complet et chiffres
initiaux : `Historique/tour_00_notes.md` et `Historique/tour_00_situation-initiale.xls`.
Il s'agit du **prévisionnel** calculé à partir des décisions saisies, pas encore des résultats réels :
les 7 autres équipes n'ont pas encore réagi et tout est remis à zéro avant le tour 1.

Univers : 1, session ESIEE LW Dec2026, instructeur Sophie Gervais de Lafond. Équipe **Vert**, 4 membres
(Matthieu BRON, Adam BRAVANT, Augustin BRENNER, Oscar BROCHARD) face à 7 équipes concurrentes :
Rouge, Bleu, Orange, Gris, Ocre, Rose, Marine.

### Décision d'équipe retenue (colonne `Vert`, base : colonne d'Augustin)

| Poste | Décision |
|---|---|
| Croissance USA / Asie / Europe | 18 % / 27 % / 8 % |
| Parts USA / Asie / Europe (Tech 1) | 13,6 % / 12,6 % / 10,2 % |
| Capacité | 90 % de la ligne USA 1 ; sous-traitance 0 ; aucune usine |
| RH | 200 ingénieurs, 7 % de départs, formation 600 USD/mois |
| Jours-homme | 50 000 : 24 394 Tech 1, 25 606 Tech 2 |
| Licences | **Tech 1 : 5 fonctionnalités** ; **Tech 2 : nouvelle tech + 1 fonctionnalité** |
| Prix USA / Asie / Europe | **300 USD** / **1 800 RMB** / **220 EUR** |
| Publicité USA / Asie / Europe | 5 580 / 10 000 / 7 600 k USD |
| Fonctionnalités | 2 partout |
| Priorités de livraison (depuis les USA) | USA > Asie > Europe |
| Finance | dette long terme **+200 000 k**, pas de dividende |

**Prévisionnel retenu : −163 392 k USD, évolution des ventes +17 %.** Les prix relevés (300 USD, 220 EUR)
valident le pari sur la pénurie ; les deux licences sont la charge qui fait basculer le résultat dans le rouge.

### Les cinq colonnes de brouillons individuels et leur prévisionnel

| Décision | Vert (équipe) | Adam | Augustin | Oscar | Matthieu |
|---|---|---|---|---|---|
| Croissance USA / Asie / Eur, % | 0 / 0 / 0 | 30 / 30 / 30 | 18 / 27 / 8 | 0 / 0 / 0 | 25 / 25 / 25 |
| Parts USA / Asie / Eur (Tech 1), % | 0 / 0 / 0 | 30 / 30 / 30 | 13,6 / 12,6 / 10,2 | 0 / 0 / 0 | 30 / 30 / 40 |
| Capacité USA ligne 1, % | 81 | 95 | 90 | 81 | 95 |
| Sous-traitance / usine / dette | 0 | 0 | dette +200 000 | 0 | 0 |
| Départs volontaires / formation USD | 0 / 300 | 8 / 300 | 7 / 600 | 0 / 300 | 4 / 300 |
| J-h Tech 1 / Tech 2 | 0 / 0 | 0 / 50 000 | 25 000 / 25 000 | 0 / 0 | 25 000 / 25 000 |
| Licence Tech 1 | aucune | 5 fonctionnalités | 3 fonctionnalités | aucune | 1 fonctionnalité |
| Licence Tech 2 | aucune | aucune | tech + 1 fonctionnalité | aucune | **tech + 2 fonctionnalités** |
| Prix USA / pub / fonct. | 280 / 5 580 / 2 | 280 / 5 580 / 7 | 300 / 5 580 / 2 | 280 / 5 580 / 2 | **200 / 12 000 / 3** |
| Prix Asie / pub / fonct. | 2 000 / 16 000 / 2 | 2 000 / 16 000 / 2 | 2 000 / 20 000 / 2 | 0 / 0 / 1 | **1 600 / 0 / 3** |
| Prix Eur / pub / fonct. | 150 / 7 600 / 2 | 150 / 7 600 / 2 | 150 / 7 600 / 2 | 150 / 7 600 / 2 | **200 / 9 000 / 2** |
| Priorité de livraison (USA) | USA, Asie, Eur | USA, Asie, Eur | USA, Asie, Eur | USA, Eur, Asie | USA, Eur, Asie |
| **Résultat prévu, k USD** | **−319 857** | **+58 574** | **−55 848** | **−303 191** | **−230 588** |
| **Évolution des ventes, %** | **−100** | **+26** | **+17** | **−100** | **−10** |

### Compte de résultat prévisionnel (colonne Matthieu, en k USD)

CA **836 000** (−10,0 % vs 929 339) ; production variable 328 628 ; fonctionnalités 75 240 ; transport et
**tarifs 0** ; R&D **400 866** (+2 313 %, soit 48 % du CA) ; publicité 21 000 ; administration 86 668 ;
total 912 402 ; **EBITDA −76 402** ; amortissements 122 400 ; **EBIT −198 802** ; charges financières 31 785 ;
**RN −230 588**. Production **4 180 k** (95 % de 4 400), coût unitaire **77,4 USD**, pertes 1,72 %.
Trésorerie **109 587 → 15 141 k USD**, aucune dette levée, aucun dividende.

Demande déclarée 16 586 k pour 4 180 k produits → **12 406 k non servis** (1 232 USA, 3 018 Asie, 8 156 Eur).
Aucune unité exportée : la demande USA déclarée (5 412 k) absorbe toute la production.

### Diagnostic

- **La baisse de prix USA (280 → 200) ne rapporte rien** : la capacité est saturée, tout est vendu quel
  que soit le prix. Au prix par défaut, le CA aurait été de 4 180 × 280 = **1 170 400 k (+26 %)** au lieu de
  836 000 : **334 M USD de CA offerts**, soit exactement l'écart avec le prévisionnel d'Adam (+26 %).
- **R&D = 401 M, dont licence Tech 2 « tech + 2 fonctionnalités » à 330 000 k** : techno sans couverture
  réseau avant le tour 2-3 et sans modèle attribué (« Aucune technologie attribuée »). Adam paie une somme
  comparable pour 5 fonctionnalités Tech 1 immédiatement vendables et sort **+58 574 k**.
- **Aucun levier d'offre** (sous-traitance 0, usine 0, dette 0) alors que 75 % de la demande déclarée est
  non servie. La sous-traitance USA (118,5 USD) sur un prix de 280 laisse 161 USD de marge : 1 000 k de
  plus = +161 M. Une usine à 140 000 k rapporte 550 k × ~200 USD ≈ 110 M/tour.
- **Pub Asie = 0** sur le marché qui croît le plus vite, tout en payant 3 fonctionnalités pour l'Asie.
  **Pub Europe 9 000 k pour 0 unité livrée** → −9 000 de marge de contribution.
- **3 fonctionnalités aux USA sur un marché saturé** : 75 240 k de coût (= 3 × 4 180 k × 6 USD), volume gagné nul.
- **Cohérence prix / priorité** : à 200 EUR l'Europe offre 190 USD de marge nette par unité (279 − 77 − 12),
  d'où la priorité Europe avant Asie — logique, mais inopérante puisque rien n'est exporté.
- **Graphes** : couverture réseau Tech 1 = 100 % partout, Tech 2 ~15 % au tour 1 et ~80 % au tour 8, Tech 3
  sous 20 % jusqu'au tour 5-6, Tech 4 en fin de jeu. Croissance saisie à 25 % partout alors que les
  conditions donnent USA 15-20 / Asie 25-30 / Europe 6-10 (Augustin a saisi 18 / 27 / 8).
- **RH** : 50 000 j-h alloués (vs 25 000) mais départs annoncés à 4 % (marché 7 %) et formation laissée à
  300 USD (contre 600 au tour précédent) : rétention promise, non financée.
- **Piège n°1** : à 11:30 la colonne **Équipe (Vert)** était encore aux valeurs par défaut (« Aucune
  modification ») ; clôturée ainsi, l'équipe aurait été calculée à 0 % de part de marché (−319 857 k,
  −100 % de ventes). Elle a ensuite été renseignée depuis la colonne d'Augustin : **−163 392 k**.
- **Écart à vérifier** : EBITDA −76 402 k au compte de résultat contre −47 402 k dans le tableau de
  trésorerie (29 000 k d'écart) — un des deux écrans n'était pas rafraîchi.

## Résultats du tour d'entraînement — les 8 équipes (export `Historique/tour_00_resultats.xls`)

Détail complet : `Historique/tour_00_notes.md`. Résumé :

| Équipe | CA | Résultat net | Volume vendu | Cours | TSR | Licences R&D |
|---|---|---|---|---|---|---|
| Marine | 1 545 254 | 311 609 | 6 100 k | **201** | **75 %** | 110 000 |
| Bleu | 1 466 792 | **409 468** | 5 685 k | 198 | 73 % | 0 |
| Rose | 1 376 122 | 359 311 | 5 400 k | 196 | 72 % | 0 |
| Ocre | 1 672 156 | 156 517 | 5 180 k | 196 | 71 % | 440 000 |
| Gris | 1 235 126 | 391 039 | 4 310 k | 190 | 66 % | 0 |
| Orange | 1 028 878 | 269 487 | 3 959 k | 171 | 49 % | 0 |
| Rouge | 1 055 208 | 25 809 | 3 324 k | 139 | 22 % | 265 000 |
| **Vert (nous)** | 1 051 801 | **−231 031** | 3 960 k | **119** | **4 %** | **540 000** |

### Les lois du jeu révélées par ce tour

1. **Le cours de l'action suit le chiffre d'affaires et la trésorerie, pas la marge.** Le classement de
   valorisation suit presque exactement `CA + trésorerie` (ratio 2,8 à 3,5 sur les 8 équipes). D'où : le
   volume passe avant la marge unitaire, et les charges qui brûlent du cash (licences) sont doublement
   punies — elles baissent le résultat *et* la trésorerie.
2. **Le prix est très élastique, et le marché est plus bas qu'on ne le croyait.** Aux USA, 250 USD → 3 469 k
   vendus (Marine, 21 % de part) ; 300 → 1 742 k (nous, 11 %) ; 400 → 870 k (Rouge). Baisser le prix
   augmente le CA et la marge totale tant que la capacité suit.
3. **La sous-traitance est le levier de volume le moins cher** : **87 USD/unité aux USA** (contre 78 en
   interne), 107-109 en Asie, plafond 1 000 k par zone. Les cinq équipes qui ont sous-traité ont vendu
   4 828 à 6 100 k unités ; celles qui ne l'ont pas fait sont restées à 3 960-4 310 k.
4. **Les licences R&D ne se remboursent pas en un tour.** Les trois meilleurs résultats (Bleu, Gris, Rose)
   n'ont acheté **aucune** licence. Nos 540 000 k de licences ont absorbé 87 % de notre marge de
   contribution (620 M). Seule exception : Ocre, 440 000 k de licences pour vendre 352 k unités de Tech 2 à
   700 USD (109 M de marge) — rentable, mais pas décisif.
5. **La course à la capacité est lancée** : personne n'a encore d'usine neuve, mais 6 équipes en ont commandé
   (Rouge +2 USA +1 Asie, Ocre +2/+1, Rose +2 Asie, Marine +2 Asie, Gris +1/+1, Orange +1 Asie). Nous : **0**.
6. **L'embauche massive est un pari payant** : Marine est passé à **1 006 ingénieurs** (811 recrutements,
   salaire 5 500 USD), Bleu à 600, Ocre à 450. Nous sommes restés à 200.
7. **L'Europe a été affamée par tout le monde** : 5 576 k de demande non servie dans l'industrie. C'est le
   marché où la marge unitaire est la plus élevée et celui que nous avons le moins servi (427 k).
8. **Le prix de transfert au coefficient 1,0 est déjà le bon réglage** : l'impôt est calculé **par zone**, sans
   consolidation. Notre perte est concentrée aux USA (35 %) où elle ne crée aucun bouclier fiscal immédiat,
   pendant que l'Asie (15 %) et l'Europe (31 %) payaient 47 681 k d'impôt.

## Tour 1 — prévisionnel en cours et prospective (captures `Tour_1/`)

Écran du 07/12 (échéance 16:40), décisions saisies à 12:40 : **ce sont les mêmes que celles du tour
d'entraînement** (mêmes licences, même capacité à 90 %, mêmes prix).

| Poste | Tour 1 (prévision) | Situation initiale |
|---|---|---|
| Chiffre d'affaires | 1 087 845 (+17,1 %) | 929 339 |
| Production variable | 307 355 | 448 167 |
| R&D | **556 610** (dont 540 000 de licences) | 16 610 |
| Transport et tarifs | 39 501 | 31 900 |
| Publicité | 23 180 | 29 180 |
| **EBITDA** | **27 010** (−90,1 %) | 273 326 |
| **EBIT** | **−95 390** | 129 326 |
| **Résultat net** | **−160 883** | 60 096 |
| Capitaux propres | 300 212 (−34,9 %) | 461 096 |
| Dette court terme imprévue | **80 894** | 1 870 |
| Trésorerie | 170 597 | 141 132 |

Point d'alerte : l'emprunt court terme « imprévu » de 80 894 k apparaît parce que la trésorerie de la zone
USA passe sous le minimum — conséquence directe des 540 000 k de licences passées en charges aux USA.
Et le prévisionnel est optimiste : au tour d'entraînement, les mêmes décisions ont donné **−231 031 k**.

### Prospective du marché (tours 1 à 7)

Le marché total passe d'environ **44 800 k unités** au tour 1 à **~116 700 k** au tour 7 (USA +17,5 %,
Asie +27,5 %, Europe +8 % par tour en scénario médian), pour une capacité industrielle de **35 200 k**
aujourd'hui. **La pénurie est structurelle et va s'aggraver** : la capacité est le facteur limitant de tout
le jeu.

| Tour | USA | Asie | Europe | Total | Techno en couverture montante |
|---|---|---|---|---|---|
| 1 | 16 958 | 10 261 | 17 617 | 44 836 | Tech 1 seule (100 %) |
| 2 | 19 925 | 13 083 | 19 026 | 52 035 | Tech 2 démarre (15-35 %) |
| 3 | 23 412 | 16 681 | 20 548 | 60 641 | **Tech 2 exploitable (50-70 %)** |
| 4 | 27 509 | 21 268 | 22 192 | 70 970 | Tech 2 domine, Tech 3 pointe |
| 5 | 32 323 | 27 117 | 23 968 | 83 408 | **Tech 3 (30-50 %)**, Tech 1 décline |
| 6 | 37 980 | 34 574 | 25 885 | 98 439 | Tech 3 comptée, Tech 4 pointe |
| 7 | 44 626 | 44 082 | 27 956 | 116 664 | Tech 4 en fin de jeu |

- **Cycle de vie d'une techno : 3 à 4 tours.** Tech 1 est en fin de vie à partir du tour 4, Tech 2 au tour 6.
  Il faut lancer la suivante *avant* que la précédente ne s'essouffle.
- **Une techno nouvelle se vend très cher** : Ocre a vendu de la Tech 2 à **700 USD** contre 250-350 USD pour
  la Tech 1. C'est là que se trouve la marge des tours 4 à 7.
- **Tech 3 et Tech 4 sont hors de portée en interne** avec 200 ingénieurs (525 642 et 1 901 482 j-h pour
  50 000 j-h par tour). Il faudra soit une licence, soit une embauche massive (Marine est déjà à
  1 006 ingénieurs, soit 250 000 j-h par tour).
- **L'Asie devient le premier marché** (10 261 → 44 082 k) et la croissance y est de 25-30 %. Le tarif
  USA→Asie est passé de 7 à 12 USD et peut encore monter : produire en Asie se justifie de plus en plus.
- **L'euro baisse** (1,4400 → 1,3968) : l'Europe rapporte moins en dollars à chaque tour.
- **Alerte Tech 2 (Tecno Analytics)** : risque de rejet sur Tech 2 en Europe et en Asie. À vérifier dans les
  conditions des tours 2-3 ; si elle persiste, la Tech 2 se vendra surtout aux USA.

### Feuille de route recommandée

| Tour | Priorité | Décisions clés |
|---|---|---|
| 1 | Reconstruire le cash | **0 licence**, prix 270 USD / 1 850 RMB / 180 EUR, **sous-traitance 1 000 k USA + 1 000 k Asie**, 1 usine USA, pub ~47 000 k, Tech 2 en R&D interne, priorité USA > Europe > Asie |
| 2 | Capacité | 2ᵉ usine (USA ou Asie), Tech 2 prête, montée en effectif R&D |
| 3 | Lancer Tech 2 | Prix premium 600-700 USD, l'Asie devient prioritaire, usine en Asie pour éviter le tarif |
| 4 | Tech 2 en volume | Arbitrage Tech 1 / Tech 2, préparation de Tech 3 (licence ou 1 000 ingénieurs) |
| 5-6 | Tech 3 | Licence Tech 3 quand la couverture dépasse 40 %, prix premium, Tech 1 abandonnée |
| 7 | Récolte | Volume et cours de l'action : c'est le TSR final qui compte |

## Tour 1 — résultats réels (export `Historique/tour_01_resultats.xls`)

Détail complet, stratégies des 8 équipes et leçons : `Historique/tour_01_notes.md`.

**Nous sommes 1ᵉʳ au TSR sur 8 : 77 %** (cours 114,29 → **202 USD**, capitalisation 3,43 → 6,06 Md USD).

| Rang | Équipe | CA | Résultat net | Cours | TSR |
|---|---|---|---|---|---|
| **1** | **Vert (nous)** | 1 603 205 | 397 643 | **202** | **77 %** |
| 2 | Bleu | 1 593 510 | 346 509 | 198 | 74 % |
| 2 | Ocre | 1 762 278 | 181 028 | 199 | 74 % |
| 4 | Rose | 1 442 191 | **417 391** | 197 | 73 % |
| 4 | Marine | 1 503 397 | 342 194 | 198 | 73 % |
| 6 | RedWiko | 1 443 373 | 392 105 | 196 | 71 % |
| 7 | Orange | 1 489 045 | 272 906 | 189 | 65 % |
| 8 | Gris | 1 195 485 | 332 279 | 177 | 55 % |

Notre compte de résultat : CA 1 603 205 ; **EBITDA 664 551** (41 %) ; EBIT 542 151 ; charges financières
8 631 ; impôt 135 877 ; **RN 397 643**. Bilan : trésorerie 550 666 ; capitaux propres **858 738** ; dette
long terme 459 789 (50 000 remboursés) ; **dette court terme 0** ; **notation AA-** (contre BBB-) ;
**gearing −11 %** ; ROCE 47 % ; PER 15 ; BNPS 13 USD.
Volumes : USA 1 885 k à 299 USD (12 %), Asie 2 009 k à 1 800 RMB (19 %), Europe 2 032 k à 209 EUR (12 %) ;
stocks 474 k seulement.

### Ce que le tour 1 valide

1. **Volume + cash = valorisation.** 1ᵉʳ au TSR sans le meilleur résultat net : le marché paie le CA et la
trésorerie, pas la marge.
2. **La sous-traitance au plafond (1 000 k par zone) est le meilleur levier de capacité** : 2 000 k de
volume pour zéro capital, contre 140 000 k par usine.
3. **L'embauche massive est rentable** : 1 000 ingénieurs pour 157 102 k de R&D, contre 508 116 k chez Ocre
qui achète des licences et finit avec un découvert de 71 611 k.
4. **Les fonctionnalités valent leur prix** : 2 → 4 = +28 % de demande pour 12 USD par unité. Nous étions à 3
   (+4,6 %) ; passer à 4 est la première optimisation du tour 2.
5. **Le rapatriement de trésorerie évite l'emprunt d'urgence** : notre dette court terme est nulle, Ocre
   en a 71 611 k et sa zone USA est tombée à 2 000 k.
6. **Attention aux stocks** : Gris (1 565 k) et Bleu (923 k) ont surproduit ; 5 203 k de stocks dans
   l'industrie annoncent une surcapacité et une guerre des prix.

### Tour 2 — ce qui change

- Les **2 usines asiatiques** commandées au tour 1 arrivent : +1 100 k de capacité, 320 000 k à financer.
- Les 7 autres équipes ont commandé **24 usines au total** (+13 200 k de capacité industrielle) : la
  pénurie va se réduire et les prix baisser.
- La **part de marché du tour 1 entre dans le calcul de la demande du tour 2** : notre 13 % nous avantage.
- La **couverture réseau Tech 2** monte vers 30-50 % au tour 3 : il faut décider maintenant du lancement
  (Ocre vend sa Tech 2 à 550 USD, soit 100 % de ce marché, mais sur 370 k unités seulement).

## Situation initiale chiffrée (export Cesim `tour_00_situation-initiale.xls`)

Les 8 équipes démarrent strictement à l'identique. Détail complet dans `Historique/tour_00_notes.md`.

- Compte de résultat : CA **929 339** ; EBITDA **273 326** (29,4 %) ; EBIT 129 326 ; **RN 60 096** (6,5 %).
- Bilan : immobilisations 816 000 ; trésorerie 141 132 ; total actif 992 912 ; capitaux propres 461 096 ;
  dette long terme 509 789 ; **gearing 80,4 %** ; **notation BBB-** ; **ROCE 11,0 %** pour un coût du
  capital de 9,0 % ; **PER 57** ; BNPA 2,00 USD ; cours 114,29 USD ; capitalisation 3 428 601 k.
- Production : 3 564 k en interne + 60 k sous-traités ; utilisation 81 % ; **coût de production interne
  123,87 USD/unité** ; pertes 2,27 % ; **1 225 k de demande non servie en Europe**.
- Marge de contribution par zone : **USA 141 USD/unité**, Asie 73, Europe 59 — le marché domestique rapporte
  deux fois plus que l'Asie et 2,4 fois plus que l'Europe.
- **Prix de transfert déjà actifs** : CA USA « généré par les prix de transferts » 287 277 k ; imports Asie
  124 408 k et Europe 100 664 k, soit 123,67 USD/unité — coefficient appliqué ≈ **1,0**.
- Création de valeur : fournisseurs 403 357 (63 %) · personnel 104 908 · actionnaires 60 096 · créanciers
  40 288 · État 28 942.
- Attention : le coût unitaire du bilan initial (123,87 USD) **n'est pas comparable** à celui d'un tour simulé
  (77,4 USD à 95 % d'utilisation). La situation de départ est une photo comptable, pas un résultat du modèle.

## État actuel

- **Tour 1 terminé, 1ᵉʳ au TSR (77 %)**. Résultats complets dans `Historique/tour_01_notes.md` ; les sections
  ci-dessous (« Tour 1 — décisions saisies », « comparaison des cinq colonnes », « état financier au 15:19 »)
  sont la trace du travail de préparation du tour 1 et n'ont plus qu'une valeur d'archive.
- Dépôt : `CONTEXT.md`, `DECISIONS.md`, `TASKS.md`, `Historique/` (une note + un export par tour),
  `Tour_0/` et `Tour_1/` (captures de décision), `Captures_plateforme/` (interface et mécanique de la demande).
  `.gitignore` protège clés et secrets.
- Mécanique clé vérifiée : la demande est répartie par un **coefficient** (prix, pub, fonctionnalités,
  promotion des technologies, part de marché du tour précédent) dont la somme des effets entre équipes fait
  zéro. Ce jeu est à somme nulle : notre part ne vient que de la performance relative.
- Prochaine étape : préparer le **tour 2** (voir `TASKS.md`) — financer les 2 usines asiatiques, passer à
  4 fonctionnalités, décider du calendrier Tech 2, et surveiller la surcapacité (24 usines commandées par
  l'industrie au tour 1).


## Tour 1 — décisions réellement saisies (captures `Tour_1/`, 14:15)

| Page | Décision saisie |
|---|---|
| Demande | croissance USA 20 / Asie 30 / Europe 5 % ; parts USA 15,0 · Asie 12,6 · Europe 10,2 % ; **Tech 2 en Asie 3,0 %** |
| Production | capacité USA ligne 1 à **90 %** (3 960 k) ; **sous-traitance 1 000 k USA Tech 1, 800 k Asie Tech 1, 200 k Asie Tech 2** → volume 5 960 k |
| Investissements | **aucune usine achetée** ; estimation de la demande tours 2-3 laissée à 0 |
| RH | **900 ingénieurs** (+714 recrutements), salaire 4 565 USD, formation 600 → **225 000 j-h** |
| R&D | j-h : Tech 1 50 000 · Tech 2 125 000 · **Tech 4 50 000** ; licences **540 000 k** (Tech 1 : 5 fonctionnalités 275 000 + Tech 2 : tech+1 fonctionnalité 265 000) |
| Marketing | USA 270 USD / 5 580 pub / 2 fonct. · Asie 1 850 RMB / 10 000 / 2 · **Asie Tech 2 3 000 RMB / 0 pub / 1 fonct.** · Europe 180 EUR / 7 600 / 2 |
| Logistique | priorité depuis les USA : **USA > Asie > Europe** ; depuis l'Asie : Asie > Europe > USA |
| Finance | aucune opération décidée → **emprunt court terme imprévu de 182 927 k**, trésorerie USA ramenée à 2 000 k |

**Chiffrage reconstitué** : CA 1 515 796 ; marge de contribution 883 171 ; R&D 626 067 ; EBITDA **+170 436** ;
EBIT +48 036 ; impôt ~99 000 (Asie 15 % + Europe 31 %, la perte USA n'est pas consolidée) ; **résultat net
≈ −91 000 k**. Le prévisionnel officiel était de −160 883 k avant l'embauche.

**Contre-proposition chiffrée** (mêmes décisions, **sans les 540 000 k de licences**, Tech 2 développée en
interne avec les 225 000 j-h, sous-traitance Asie portée à 1 000 k en Tech 1) : CA ≈ 1 487 000 ;
EBITDA **≈ +690 000** ; résultat net **≈ +431 000** ; aucune dette d'urgence. **Écart : +522 000 k.**

Trois erreurs à corriger avant l'échéance :
1. **Licence Tech 1 (275 000 k)** alors que 2 fonctionnalités sur 7 sont installées : perte sèche.
2. **Licence Tech 2 (265 000 k)** pour 41 M de marge ce tour, alors que 900 ingénieurs permettent de la
   développer en interne en 1 à 2 tours.
3. **50 000 j-h sur Tech 4** (1 680 716 j-h nécessaires, soit 3 % de progression) : à basculer sur Tech 2/3.

## Tour 1 — comparaison des cinq colonnes (`Tour_1/comparaison_tour1.png`, 14:39)

| Décision | Vert (équipe) | Adam | Augustin | Oscar | Matthieu |
|---|---|---|---|---|---|
| **Résultat prévu, k USD** | **−160 710** | **394 705** | **460 920** | **463 139** | **264 599** |
| Évolution des ventes | +17 % | +82 % | +76 % | +76 % | +56 % |
| Capacité USA ligne 1 | 90 % | 100 % | 100 % | 100 % | 90 % |
| Sous-traitance USA / Asie | 0 / 0 | 1 000 / 1 000 | 1 000 / 1 000 | 1 000 / 1 000 | 1 000 / 1 000 |
| Usines achetées USA / Asie | 0 / 0 | 1 / 1 | 0 / **2** | 0 / **2** | 1 / 0 |
| Ingénieurs | 200 | 1 000 | 600 | 600 | 900 |
| Salaire / formation | 4 000 / 600 | 5 000 / 800 | 4 300 / 800 | 4 700 / 700 | 4 565 / 600 |
| J-h Tech 1 / Tech 2 | 0 / 0 | 0 / 250 000 | 24 394 / 125 606 | 24 394 / 125 606 | 0 / 225 000 |
| Licence Tech 1 | 5 fonct. | 2 fonct. | **aucune** | **aucune** | 3 fonct. |
| Licence Tech 2 | tech+1 | **aucune** | **aucune** | **aucune** | **aucune** |
| Prix USA / Asie / Europe | 300 / 1 800 / 220 | 320 / 1 600 / 220 | 260 / 1 900 / 185 | 260 / 1 900 / 185 | 270 / 1 850 / 180 |
| Pub USA / Asie / Europe | 5 580 / 10 000 / 7 600 | 10 000 / 1 000 / 7 000 | 13 000 / 8 000 / 11 000 | 13 000 / 8 000 / 11 000 | 12 000 / 10 000 / 10 000 |
| Fonctionnalités USA / Europe | 2 / 2 | 4 / 4 | 2 / 2 | 2 / 2 | 2 / 2 |
| Priorité USA Tech 1 | USA>Asie>Eur | USA>Asie>Eur | USA>Eur>Asie | USA>Eur>Asie | USA>Eur>Asie |
| Transferts internes | 0 | Eur→USA −200 000 | 0 | 0 | Asie −120 000 · Eur −70 000 |

- **La colonne Équipe n'a pas été mise à jour** : elle est encore au jeu de décisions du tour d'entraînement
  (0 sous-traitance, 0 usine, 2 licences) et affiche **−160 710 k**. Clôturer là donnerait le pire résultat
  des cinq colonnes, à ~620 000 k du meilleur.
- **Les trois meilleures colonnes ont zéro licence** et 100 % de capacité + 2 000 k sous-traités. C'est la
  confirmation des résultats du tour d'entraînement.
- **Oscar et Augustin sont quasi identiques** (écart 2 219 k, soit 0,5 %) : mêmes prix, mêmes usines en Asie,
  600 ingénieurs, aucune licence.
- **Matthieu est 198 000 k derrière Oscar** pour trois raisons : une licence Tech 1 de 3 fonctionnalités
  (~165 000 k), 300 ingénieurs de plus (~31 000 k) et une capacité à 90 % au lieu de 100 % (−440 k unités).
- **Adam est le plus faible des trois** : prix Asie cassé à 1 600 RMB avec la publicité coupée à 1 000 k —
  incohérent, et il ne récupère pas la demande.
- **Seul Matthieu a traité le financement** (rapatriement de 190 000 k). Les deux colonnes à 2 usines en Asie
  (320 000 k de capex pour une zone qui démarre à 2 000 k de trésorerie) devront financer au tour 2 : sans
  transfert interne, la plateforme contractera un emprunt court terme imprévu.

## Tour 1 — état financier au 15:19 (`Tour_1/actuel_tour1.png`)

Colonne Matthieu : CA **1 702 971** (+83,2 %) ; R&D 157 142 (dont 55 000 de licence Tech 1 « 1
fonctionnalité ») ; **EBITDA 775 496** ; EBIT 653 096 ; **charges financières nettes 12 018** ; impôt
~231 000 ; **résultat net 409 830**.

Décisions financières saisies : **dette long terme −50 000 k** ; aucun dividende, aucune émission ;
**transferts USA → Asie +200 000 et USA → Europe −200 000**.

Santé financière : marge d'EBITDA 45,5 %, charges financières à 0,7 % du CA. Après le tour, les fonds
propres passent à ~870 900 k et la dette nette devient **négative** (≈ −160 000 k) : la note doit remonter,
donc les taux baisser de 6,4 % vers 4 %.

Point de vigilance : la zone Europe ne démarre qu'avec 29 545 k de trésorerie. Un rapatriement de 200 000 k
la ferait passer sous le minimum de 2 000 k et déclencherait un **emprunt court terme imprévu à 8 %** en
Europe — ce qui annule le gain du remboursement de 50 000 k. À ramener autour de 140 000-150 000 k et à
vérifier sur le graphique « Gestion de la trésorerie internationale ».

## Tour 2 — comparaison des cinq colonnes (`Tour_2/Tour2_v1.png`, 08/12)

Échéance 08/12 11:30. **Tech 2 est disponible** : le développement interne du tour 1 (237 000 j-h) a abouti,
Adam et Augustin la produisent et la vendent. Le **plafond de sous-traitance est passé à ~1 129 k par zone**.

| Décision | Vert (report) | Adam | Augustin | Oscar | Matthieu |
|---|---|---|---|---|---|
| **Résultat prévu, k USD** | 567 361 | 180 255 | **937 630** | 567 361 | 524 421 |
| Évolution des ventes | +19 % | +48 % | **+88 %** | +19 % | +26 % |
| Ingénieurs | 1 000 | **3 635** | 1 858 | 1 000 | 1 800 |
| Salaire mensuel | 4 730 | **10 000** | 4 800 | 4 730 | 4 730 |
| J-h Tech 2 / Tech 4 | 0 / 0 | 326 750 / **565 000** | 163 700 / 0 | 0 / 0 | 83 000 / **367 000** |
| Usines achetées USA / Asie | 0 / 0 | **1 / 3** | **0 / 4** | 0 / 0 | 0 / 1 |
| Capacité USA (T1 / T2) | 100 / 0 | 70 / 30 | 60 / 40 | 100 / 0 | 90 / 0 |
| Capacité Asie (T1 / T2) | 0 / 0 | 60 / 40 | 70 / 30 | 0 / 0 | 90 / 0 |
| Sous-traitance USA (T1 / T2) | 1 000 / 0 | 1 000 / 0 | 629 / 500 | 1 000 / 0 | **1 129 / 0** |
| Prix USA T1 / T2 | 299 / — | 270 / 450 | **265 / 580** | 299 / — | 275 / — |
| Prix Asie T1 / T2 | 1 800 / — | 1 935 / **6 321** | 1 846 / 3 500 | 1 800 / — | 1 850 / — |
| Prix Europe T1 / T2 | 209 / — | 170 / 450 | 200 / 400 | 209 / — | 195 / — |
| Fonctionnalités (partout) | 3 | 3 | 3 | 3 | 3 |
| Dette long terme | 0 | 0 | 0 | 0 | **0** |
| Transferts (Asie / Europe) | +200 k / −200 k | 0 / −200 k | +200 k / −100 k | +200 k / −200 k | +150 k / 0 |

### Ce qu'il faut retenir

1. **Tech 2 est le levier du tour, pas Tech 4.** Augustin gagne avec Tech 2 à 580 USD aux USA (10 % de part),
   400 EUR en Europe et 3 500 RMB en Asie, plus 6 usines asiatiques et 2 258 k sous-traités. Son prévisionnel
   est de **937 630 k**, soit 1,65 fois la meilleure alternative.
2. **Le pari Tech 4 coûte cher maintenant.** Matthieu (1 800 ingénieurs, 367 000 j-h sur Tech 4) tombe à
   524 421 k, **sous le statu quo** (567 361 k). Adam, avec 3 635 ingénieurs à 10 000 USD (436 000 k par tour
   de salaires) et 565 000 j-h sur Tech 4, s'effondre à **180 255 k**.
3. **Personne n'installe 4 fonctionnalités** : tout le monde reste à 3. Passer à 4 vaut **+12,8 % de demande**
   pour 6 USD par unité — c'est la demande gratuite que personne ne prend.
4. **Personne ne s'endette.** Augustin engage pourtant 960 000 k de capex (2 + 4 usines asiatiques) avec zéro
   dette : il paiera en trésorerie et se privera de marge de manœuvre.
5. **Les erreurs à ne pas copier** : 3 635 ingénieurs à 10 000 USD (Adam), Tech 2 à 6 321 RMB en Asie
   (Adam), priorité de livraison depuis l'Asie vers les USA (27 USD de fret) et 300 800 j-h laissés inutilisés
   (Augustin).

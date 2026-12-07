# Contexte du projet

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

**1. La demande est saisie par nous, pas calculée par le marché.**
Sur la page `Demande`, on déclare la part de marché visée par produit et par zone ; c'est cette valeur qui
pilote ventes et production. Méthode officielle en 3 étapes : estimer la croissance totale du marché →
répartir entre technologies → estimer notre part **dans chaque technologie**, puis la convertir en part du
marché total. Exemple du guide : Techno 1 = 60 % du marché, on vise 20 % de cette techno → saisir
60 % × 20 % = **12 %**. Erreur classique : saisir 20 %.

**2. La couverture réseau n'est pas une prévision de demande.**
Elle indique la part de la population réellement équipée par technologie, marché par marché. Hors
couverture, personne n'achète, même avec la meilleure offre. Les réseaux se déploient d'abord dans les
zones denses ; une techno nouvelle est jugée plus attractive à caractéristiques égales. Développer toutes
les technologies est trop coûteux : il faut **choisir une trajectoire**.

**3. La capacité est rigide et la production est pilotée par la demande.**
- 2 zones de production (USA, Asie) × 2 lignes maximum = **4 lignes**, et **4 technologies différentes
  productibles au plus** simultanément.
- Les usines sont au départ uniquement aux USA. Un investissement met **deux tours** à être opérationnel →
  toute décision de capacité doit être prise avec 2 tours d'avance.
- Pas de stocks dans le cas Mobile par défaut : si la demande est surestimée, la production est réduite
  automatiquement avec une **pénalité de 5 à 10 %** sur les coûts ; si elle est sous-estimée, la production
  **n'augmente pas** et les ventes sont perdues.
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

### Modules : ce qui est actif dans notre session

Le cas Mobilé par défaut désactive stocks, RH, ESG/RSE ; l'instructeur doit les activer. **Constaté sur
notre session** (fichiers `tutoriel.md`, `Note_visio.md`, `Captures_plateforme/`) :

- **RH activé** (étape 6 du tutoriel de la session : « gérer la capacité de votre département R&D ») →
  la R&D interne se pilote en effectif ainsi qu'en budget ; il faut synchroniser projets et jours-homme.
- **Trois décisions RH par tour** : effectif, salaire mensuel, budget formation mensuel. Rotation ←
  salaire, formation, performance de l'entreprise, taux d'occupation ; productivité ← attractivité
  salariale, formation cumulée, faible turnover.
- **Achats/RSE** : 5 fournisseurs de composants notés étoiles (éthique, durabilité) à prix différents ;
  changer de fournisseur a un coût fixe ; des études indépendantes permettent d'anticiper les évolutions.
  À confirmer selon que la page `Achats` est visible ou non.
- **ESG complet** (si présent) : énergie renouvelable, recyclabilité, amélioration des process (moins de
  CO2/énergie/eau mais coûts ou capacité en hausse), priorités de formation, politiques de travail,
  service client/garantie/protection des données (sanctions en % du CA), certifications conditionnées à la
  performance ESG réelle. Le ciblage marketing « développement durable » remplace alors « visibilité ».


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
- Note de visio à vérifier : « ne pas investir dans plus de 3–4 usines par tour, au moins jusqu'au tour 4 »,
  la demande étant forte au début. Le plafond structurel est de 2 lignes par zone (4 au total), avec
  **deux tours de délai** entre décision et mise en service — l'important est de ne pas surdimensionner
  avant d'avoir une idée fiable de la demande.

### Conditions de marché du tour en cours

- **Croissance de la demande annoncée** : Asie **25–30 %**, Europe **6–10 %**, USA **15–20 %** — nettement
  au-dessus des prévisions « moyennes » de la description du cas. Les consommateurs attendent une baisse
  des prix après la fin de l'entente.
- **Tarifs douaniers USA → Asie : 12 USD/unité contre 7 USD l'an dernier** (+5 USD). Coûts de production
  inchangés. Conséquence directe : exporter depuis les USA vers l'Asie coûte 5 USD de plus par unité →
  renforce l'intérêt d'une capacité de production locale en Asie, à mettre en regard du coût et du délai
  de construction et de la courbe d'apprentissage.
- **Fiscalité Europe : impôt sur les sociétés harmonisé à 31 %** dans toute l'UE ; crainte d'une hausse
  supplémentaire et d'une **baisse de l'euro** annoncée.
- **Alerte produit sur la Technologie 2** : une étude de Tecno Analytics sur 100 utilisateurs européens et
  100 asiatiques conclut que la Tech 2 « rend les gens dingues » ; deux semaines après l'expérience,
  presque tous présentaient des symptômes de rejet (nausées, dépression, insomnie, perte d'appétit et de
  poids, migraines). À traiter comme un **risque de réputation/demande sur la Tech 2 en Europe et en Asie**
  au moment d'arbitrer licences, fonctionnalités et calendrier de lancement — et vérifier dans les
  `Conditions de marché` du tour suivant si l'événement est temporaire ou persistant.

## État actuel

- Dépôt partagé initialisé (`main`), travail en cours à plusieurs : `CONTEXT.md`, `Conditions_de_Marche.md`,
  `tutoriel.md`, `Note_visio.md` et `Captures_plateforme/` (23 captures de l'interface, non encore dépouillées).
  `.gitignore` protège déjà clés et secrets.
- Contexte documenté à partir des PDF (07/12/2026) puis enrichi avec le fonctionnement officiel de la
  plateforme Cesim Global Challenge (guide FR, présentation GC, principes de valorisation) et avec les
  paramètres réels de la session (7 tours, RH activé, conditions de marché du tour).
- Prochaine étape : dépouiller `Captures_plateforme/` pour figer l'état initial chiffré (capacité, prix,
  parts, cours de l'action, fournisseurs), puis écrire le plan d'action et la répartition des rôles dans `TASKS.md`.


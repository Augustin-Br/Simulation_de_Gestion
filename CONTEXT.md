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

## État actuel

- Dépôt partagé initialisé (`main`, dernier commit local `366340d init`), contenu dupliqué en EN/FR dans `*.pdf`.
- Contexte documenté à partir des PDF (07/12/2026). Prochaine étape : lecture des briefings/paramètres de
  la simulation et plan d'action initial (voir `TASKS.md`).

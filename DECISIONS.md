# Décisions techniques & choix validés

<<<<<<< HEAD
## Tour de test : risque maximal, un levier par zone

- **Le tour en cours est un essai, les résultats ne comptent pas** → on l'utilise pour acheter de
  l'information, pas du résultat. Justification : un tour officiel ne permet pas de se tromper exprès.
- **Un levier isolé par zone** (Asie = prix, Europe = fonctionnalités + Tech 2, USA = publicité) plutôt que
  tout changer partout. Justification : un seul tour donne un seul point de mesure ; avec trois leviers
  séparés on obtient trois élasticités au lieu d'un mélange inexploitable.
- **Licence Tech 2 + lancement européen à petite part** malgré l'alerte Tecno Analytics. Justification :
  savoir si l'alerte tue vraiment la demande vaut plus que le coût de la licence, et conditionne le
  lancement Tech 2 de tous les tours suivants.
- **Usine en Asie achetée dès maintenant** (160 000 k USD). Justification : le tour est gratuit, autant
  observer le flux d'investissement et la mise en service au tour suivant.
- **Pénurie provoquée volontairement** (demande 6 700 k pour 5 400 k d'offre). Justification : c'est le seul
  moyen de voir comment le système répartit les ventes perdues et si les priorités de livraison marchent.
- **Aucun dividende ni rachat ce tour.** Justification : le cash sert aux paris ; le sujet sera traité au
  premier tour officiel.
- Le plan « tour officiel » reste dans `TASKS.md` et reprend la main dès que les résultats comptent.

## Règles tirées du tour d'entraînement (07/12)

- **On ne baisse pas un prix quand on est contraint par la capacité.** À 95 % d'utilisation, tout est vendu
  quel que soit le prix : la baisse de 280 → 200 USD a coûté 334 M de CA sans gagner une unité. Justification :
  le levier prix ne sert que s'il reste des unités invendues.
- **Le risque doit être pris du côté de l'offre, pas de la demande.** Les leviers risqués sont la
  sous-traitance (118,5 USD/unité), l'usine (140 000 k, livrée au tour suivant) et la dette ; laissés à zéro,
  ils coûtent plus cher que la prudence.
- **Pas de licence Tech 2 avant que la couverture réseau ne dépasse ~40 %.** La licence Tech 2 à 330 000 k
  achetée au tour 1 finance un marché inexistant ; une licence de fonctionnalités Tech 1, elle, se vend
  immédiatement (cf. le +58 574 k d'Adam contre −230 588 k).
- **Jamais de publicité sur un marché qu'on ne peut pas livrer.** 9 000 k de pub Europe pour 0 unité livrée.
- **Jamais 0 de publicité sur l'Asie**, marché qui croît le plus vite (25-30 %).
- **La priorité de livraison se déduit de la marge nette par unité** (prix local converti − coût de
  production − transport) : aux prix par défaut, USA 202,6 > Asie 142,6 > Europe 120,1 USD.
- **Les fonctionnalités se paient à l'unité vendue** (6 USD/fonctionnalité) : sur un marché saturé, chaque
  fonctionnalité payée est une perte sèche (3 × 4 180 k × 6 = 75 240 k).
- **Toujours enregistrer la colonne Équipe** : une colonne vide se calcule à 0 % de part de marché.

## Règles confirmées par les résultats réels du tour d'entraînement

- **Le volume passe avant la marge unitaire.** Le cours de l'action suit presque exactement `CA + trésorerie`
  (ratio 2,8 à 3,5 sur les 8 équipes) : c'est le volume qui fait la valorisation, pas le taux de marge. Nous
  sommes derniers (cours 119, TSR 4 %) avec le plus faible volume et la plus grosse charge R&D.
- **Prix bas assumé** : 250-280 USD aux USA, 165-200 EUR en Europe, 1 800-1 900 RMB en Asie. Vérifié :
  250 → 3 469 k vendus, 300 → 1 742 k, 400 → 870 k (plus 1 792 k d'invendus).
- **Sous-traiter au maximum (1 000 k par zone) avant d'acheter des usines** : 87 USD/unité aux USA contre
  78 en interne, sans capital engagé. Tous les gros vendeurs l'ont fait, nous pas.
- **Zéro licence R&D** tant que le volume n'est pas là : 540 000 k chez nous contre 0 chez les trois
  meilleurs résultats. Les licences coûtent deux fois — résultat et trésorerie.
- **La page `Demande` est une estimation budgétaire, pas une décision.** Vérifié : 13,6 % saisi aux USA →
  10,7 % obtenu ; 12,6 % en Asie → 19 % ; 10,2 % en Europe → 4 %.
- **Priorité de livraison = marge nette par unité**, recalculée à chaque tour. Servir l'Asie (105 USD/unité)
  avant l'Europe (205 USD) a coûté ~99 M USD.
- **L'impôt est calculé par zone, sans consolidation** : une perte aux USA ne compense pas les bénéfices
  Asie/Europe. Ne pas compter sur les pertes pour réduire l'impôt du tour.
- **La notation de crédit est un actif** : passée de BBB- à CCC, nos taux sont à 7 % / 8 % contre 4 % / 5 %
  pour les concurrents. Éviter l'emprunt court terme imprévu.

## Règles validées par le tour 1 (1ᵉʳ au TSR, 77 %)

- **Le volume et le cash font la valorisation.** 1ᵉʳ au TSR sans le meilleur résultat net (Rose : 417 391
  contre 397 643) : le marché paie le CA et la trésorerie, pas la marge.
- **La demande est un jeu à somme nulle**, répartie par un coefficient dont la somme des effets fait zéro
  (capture `Captures_plateforme/effets-sur-la-demande-tech1.png`). Conséquences chiffrées :
  - **prix** : au-dessus de la moyenne = −39 % de demande (Ocre à 350 USD), en dessous = +35,5 % (Marine
    à 250) ; c'est le levier dominant ;
  - **fonctionnalités** : 2 = −11 %, 3 = +4,6 %, 4 = +17,4 % → **passer à 4 fonctionnalités** partout où
    la marge le permet (12 USD par unité pour +28 % de demande) ;
  - **publicité** : ±5 % seulement, ne pas surinvestir ;
  - **part de marché du tour précédent** : compte à partir du tour 2 → ne jamais sacrifier du volume.
- **Sous-traiter au plafond (1 000 k par zone) avant d'acheter des usines** : 2 000 k de volume pour zéro
  capital, contre 140 000 k par usine. Les usines viennent ensuite, pour la capacité structurelle.
- **L'embauche massive est rentable** : 1 000 ingénieurs = 157 102 k de R&D et Tech 2 en interne, contre
  508 116 k chez Ocre qui achète des licences et finit avec 71 611 k de découvert.
- **Rapatrier la trésorerie des filiales** plutôt que laisser la plateforme contracter un emprunt court
  terme : notre dette court terme est nulle et nos charges financières tombent à 8 631 k, contre 71 611 k
  de découvert chez Ocre.
- **Produire au plus près de la demande.** Un stock invendu coûte 9 % de coût du capital + 10 USD/unité :
  Gris (1 565 k de stocks) finit dernier au TSR malgré un bon résultat net.
- **Surveiller la surcapacité** : l'industrie a commandé 24 usines au tour 1 (+13 200 k de capacité) alors
  que 5 203 k de stocks dormaient déjà. La guerre des prix arrive ; il faudra baisser les prix avant les
  autres, pas après.
=======
Journal chronologique. Chaque entrée : décision, justification chiffrée, source.
Le détail opérationnel et les règles réutilisables sont dans `STRATEGIE.md`.

## D1 — Pas de licences de fonctionnalités (07/12/2026)

Rejeté : 5 fonctionnalités Tech 1 (275 000 k) + Tech 2 avec 1 fonctionnalité (265 000 k).
Justification : 540 000 k, soit 2 années d'EBITDA ; au tour d'essai, la colonne qui les a achetées
a terminé dernière (TSR 4,4 %, résultat net −231 031 k, notation CCC, intérêts à 7-8 % au lieu
de 4,1 %). Une fonctionnalité développée en interne coûte 24 394 j-h ≈ 7,7 M, soit 7 fois moins.
Règle : une licence n'a de valeur que si elle est immédiatement commercialisée (production + prix + pub).

## D2 — Saturation de la capacité (07/12/2026)

100 % de production interne (4 400 k) + 1 000 k de sous-traitance USA + 1 000 k Asie = 6 400 k.
Justification : coût du stock 5,00 USD/unité (+3,4 % d'opportunité) contre 124 à 170 USD de marge
par unité vendue. Asymétrie de 1 à 20 en faveur de la production maximale. Au tour d'essai, les
quatre premières équipes produisaient toutes 5 100 à 6 400 k ; la nôtre, à 3 960 k, avait la plus
faible part (10,4 %).

## D3 — Prix au niveau du marché, jamais au-dessus (07/12/2026)

Tour 1 : USA 260 USD, Asie 1 900 RMB, Europe 185 EUR.
Justification : élasticités mesurées −2,64 (USA), −2,82 (Asie), −1,65 (Europe) ; la demande
calculée à ces prix est de ~6 400 k, exactement la capacité. Au tour d'essai, notre prix europeen
de 220 EUR (le plus élevé) nous a laissé 3,6 % de part contre 11 à 21 % pour les concurrents à
165-200 EUR.

## D4 — Tech 2 par la R&D interne, pas par licence (07/12/2026)

600 ingénieurs (150 000 j-h/tour) : 24 394 j-h sur Tech 1 (3e fonctionnalité, disponible tour 2),
125 606 j-h sur Tech 2 (disponible tour 3). Coût ~55 M/an contre 265 M de licence.
À 600 ingénieurs, Tech 3 (525 642 j-h) resterait hors délai : elle est écartée du plan.

## D5 — Prix de transfert au coefficient 1,0 (07/12/2026)

Justification : fiscalité USA 35 %, Europe 31 %, Asie 15 %. Les ventes internes du tour d'essai
étaient facturées au coût (172 133 k pour 2 218 k unités = 77,6 USD), et les seules zones
rentables étaient l'Asie (+146 479 k) et l'Europe (+48 592 k). Augmenter le coefficient
rapatrierait le bénéfice aux USA, où il est le plus taxé.

## D6 — Une seule usine asiatique au tour 1 (07/12/2026)

Écarté : deux usines immédiates (1 100 k de capacité pour une demande asiatique de ~1 500 k,
alors que la sous-traitance apporte déjà 1 000 k). Une usine (550 k) suffit au tour 1 ; la seconde
sera décidée au tour 2 sur les chiffres réels. Une usine asiatique économise 27 USD/unité de fret
sur les ventes asiatiques.

## D7 — Pas de dividende ni d'emprunt au tour 1 (07/12/2026)

Le cash initial (141 M) et le cash-flow financent l'usine ; l'emprunt long terme est réservé au
paiement des usines au tour 2. Le TSR se construit d'abord par l'EPS : à EPS 15,6 contre 2,0 au
départ, le cours est le principal moteur.

## D8 — Feuille de route 7 tours de Gemini : partiellement rejetée (07/12/2026)

Conservé : montée en capacité en Asie, Tech 2 en interne, remontée du cash aux actionnaires en
fin de partie, baisse des prix si surcapacité.
Rejeté : « basculer 2 à 3 lignes USA sur Tech 2 » (il n'existe que 2 lignes par zone) ; « lancer
Tech 3 au tour 3 » (3,5 tours de R&D, donc tour 6-7, pour une couverture réseau encore marginale) ;
« règle des fournisseurs RSE, onglet Achats » (page inexistante dans notre session).
>>>>>>> 46b2b80 (Stratégie validée tour 1, modèle de demande calibré et playbook réutilisable)

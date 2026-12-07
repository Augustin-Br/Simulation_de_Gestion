# Décisions techniques & choix validés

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

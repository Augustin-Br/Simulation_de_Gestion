# Répartition des tâches

## Tour d'entraînement 1 — joué, résultats analysés (07/12)

- [x] Décision d'équipe enregistrée (colonne `Vert`) et captures archivées dans `Tour_0/`.
- [x] Export de la situation initiale et export des résultats archivés dans `Historique/`.
- [x] Analyse complète : `Historique/tour_00_notes.md`, résumé dans `CONTEXT.md`.
- [ ] Confirmer dans `Planning` que le tour d'entraînement est bien sans effet sur le tour 1.
- [ ] **Vérifier que la colonne Équipe (`Vert`) est renseignée avant chaque échéance** (elle était vide à
      11:30 au tour d'entraînement).

**Où nous en sommes : 8ᵉ sur 8.** Résultat net −231 031 k, cours 119 USD, TSR 4 % — contre 75 % pour
Marine. Cause principale : 540 000 k de licences R&D (51 % du CA) sans le volume qui va avec.

## Tour 1 officiel — ce qu'il faut faire

### 1. Cadrage
- [ ] Confirmer l'échéance dans `Planning` et le critère de notation (TSR).
- [ ] Localiser la saisie des **prix de transfert** (page `Logistique` ou `Impôts`) — le coefficient 1,0 est
      déjà le bon réglage fiscal.

### 2. Prix — viser le volume, pas la marge
Le cours de l'action suit **CA + trésorerie** : le volume passe avant la marge unitaire.
- [ ] USA : **250–280 USD** (Marine a vendu 3 469 k à 250, nous 1 742 k à 300, Rouge 870 k à 400).
- [ ] Europe : **165–200 EUR** (Bleu 165 → 20 % de part ; Rose 170 → 21 % ; notre 220 → 4 %).
- [ ] Asie : **1 800–1 900 RMB** (nous étions les moins chers à 1 800 et leaders avec 19 %).
- [ ] Ne jamais laisser un prix au-dessus du marché : c'est du stock ou des ventes perdues (Rouge : 1 792 k
      d'invendus à 400 USD).

### 3. Capacité — le levier le moins cher
- [ ] **Sous-traiter 1 000 k aux USA et 1 000 k en Asie** : 87 USD/unité aux USA (contre 78 en interne),
      107-109 en Asie, et surtout **aucun capital engagé**. C'est ce que tous les gros vendeurs ont fait.
- [ ] Sous-traiter en Asie évite les 27 USD de fret vers ce marché.
- [ ] Commander **au moins une usine** (140 000 k aux USA, 160 000 k en Asie, livrée au tour suivant) : six
      équipes en ont déjà commandé, nous sommes les seuls à zéro.
- [ ] Utilisation interne 90–100 % : c'est le niveau des gagnants.

### 4. R&D — aucune licence ce tour
- [ ] **Zéro licence** : les trois meilleurs résultats (Bleu, Gris, Rose) n'en ont acheté aucune. Nos
      540 000 k ont absorbé 87 % de notre marge de contribution.
- [ ] Tech 2 en interne uniquement, et seulement si la couverture réseau le justifie (Ocre a payé 440 000 k
      pour 352 k unités vendues).
- [ ] Monter l'effectif R&D (Marine : 1 006 ingénieurs, Bleu : 600) plutôt qu'acheter des licences.

### 5. Demande et logistique
- [ ] La page `Demande` ne sert qu'à budgéter : nos parts saisies (13,6 / 12,6 / 10,2 %) ont donné
      10,7 / 19 / 4 % en réel. Ne pas y passer de temps, ne pas croire que déclarer plus fait vendre plus.
- [ ] **Priorité de livraison = marge nette par unité**, recalculée à chaque tour. Au tour d'entraînement,
      servir l'Asie (105 USD/unité) avant l'Europe (205 USD) a coûté ~99 M.
- [ ] Surveiller la demande insatisfaite par zone dans `Stocks` : 5 576 k d'Europe non servie dans
      l'industrie, c'est le marché à prendre.

### 6. Finance
- [ ] Éviter l'emprunt court terme « imprévu » (Rouge : 183 519 k, notation dégradée).
- [ ] La dette long terme est moins chère quand la notation est bonne : la nôtre est tombée à **CCC**,
      taux 7 % LT / 8 % CT contre 4 % / 5 % pour les autres.
- [ ] Trésorerie > 2 000 k par zone ; la nôtre est à 2 000 k pile aux USA.

### 7. Clôture
- [ ] Relire `Liste des décisions` et **enregistrer la colonne Équipe** avant l'échéance.

## Routine après chaque tour

- [ ] Télécharger l'export Cesim et le ranger en `Historique/tour_NN_resultats.xls`.
- [ ] Écrire `Historique/tour_NN_notes.md` : décisions, prévision vs réel, stratégie de chaque concurrent.
- [ ] Mettre à jour le bilan : gearing, trésorerie par zone, notation, ROCE vs 9 %, cours et TSR.
- [ ] Mettre à jour `CONTEXT.md` et `DECISIONS.md`, puis commit.

## Rôles
- [ ] Répartir : prix/demande, production/capacité, R&D/RH, finance, saisie et enregistrement final.

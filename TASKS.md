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

Écran de référence : `Tour_1/` (prévisionnel −160 883 k avec les décisions du tour d'entraînement).
**Tout ce qui suit vise à le remplacer**, pas à l'ajuster.

### 1. Cadrage
- [ ] Confirmer l'échéance dans `Planning` et le critère de notation (TSR).
- [ ] Vérifier la date/heure réelle de clôture : l'écran affiche 16:40.

### 2. Le geste qui change tout : retirer les licences
- [ ] **Annuler les 540 000 k de licences R&D.** Elles expliquent à elles seules le passage de +379 000 à
      −160 883 k, l'emprunt d'urgence de 80 894 k et la chute des capitaux propres à 300 212 k.
- [ ] Tech 2 en **R&D interne** (≈ 78 899 j-h, soit 2 tours à 50 000 j-h) : disponible au tour 3, quand la
      couverture réseau atteint 50-70 %. Coût : zéro charge supplémentaire.
- [ ] Aucune licence de fonctionnalités : 2 fonctionnalités suffisent, comme les trois meilleurs résultats.

### 3. Prix — viser le volume
- [ ] USA **270 USD** (contre 300) ; Asie **1 850 RMB** (contre 1 800) ; Europe **180 EUR** (contre 220).
- [ ] Marge nette par unité obtenue : USA 180 · Europe 149 · Asie 111 → **priorité USA > Europe > Asie**.

### 4. Capacité — le levier le moins cher
- [ ] **Sous-traiter 1 000 k aux USA et 1 000 k en Asie** (87 et 107 USD/unité, sans capital engagé) :
      volume possible 6 400 k au lieu de 3 960 k.
- [ ] Commander **1 usine aux USA** (140 000 k, livrée au tour 2), financée par de la dette long terme à 4 %.
- [ ] Utilisation interne 95-100 %.

### 5. Marketing
- [ ] Publicité ~**47 000 k** au total (20 000 USA / 15 000 Asie / 12 000 Europe), soit 3 % du CA.
      Les gros vendeurs étaient à 54 000-56 000 k, nous à 23 180 k.

### 6. RH
- [ ] Recruter **+200 ingénieurs** (→ 400, soit 100 000 j-h par tour) : 800 k de recrutement, ~14 000 k de
      salaires en plus. C'est le prix d'accès à Tech 3 sans licence.
- [ ] Formation 600 USD/mois, départs annoncés réalistes (7 %).

### 7. Demande et logistique
- [ ] La page `Demande` ne sert qu'à budgéter : ne pas y passer de temps.
- [ ] **Priorité de livraison USA > Europe > Asie**, recalculée sur la marge nette par unité.
- [ ] Stocks : viser 95-100 % d'écoulement (9 % de coût du capital + 10 USD/unité de gestion).

### 8. Finance
- [ ] **Ne pas rembourser la dette long terme** ; l'emprunt court terme « imprévu » doit disparaître avec les
      licences.
- [ ] Trésorerie > 2 000 k par zone, surtout aux USA.

### 9. Clôture
- [ ] Relire `Liste des décisions` et **enregistrer la colonne Équipe** avant l'échéance.

## Routine après chaque tour

- [ ] Télécharger l'export Cesim et le ranger en `Historique/tour_NN_resultats.xls`.
- [ ] Écrire `Historique/tour_NN_notes.md` : décisions, prévision vs réel, stratégie de chaque concurrent.
- [ ] Mettre à jour le bilan : gearing, trésorerie par zone, notation, ROCE vs 9 %, cours et TSR.
- [ ] Mettre à jour `CONTEXT.md` et `DECISIONS.md`, puis commit.

## Rôles
- [ ] Répartir : prix/demande, production/capacité, R&D/RH, finance, saisie et enregistrement final.

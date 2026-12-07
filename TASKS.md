# Répartition des tâches

## Tour d'entraînement 1 — joué, analysé (07/12, 12:00)

Décisions d'équipe enregistrées et dépouillées : `Historique/tour_00_notes.md`, `CONTEXT.md`, `Tour_0/`.
Prévisionnel retenu : **−163 392 k USD, ventes +17 %** (base : colonne d'Augustin).

- [x] Relever les décisions et le prévisionnel des 5 brouillons individuels.
- [x] Diagnostic chiffré : baisse de prix USA coûteuse, licence Tech 2 prématurée, aucun levier d'offre.
- [x] Décision d'équipe enregistrée dans la colonne `Vert` (prix relevés, deux licences, dette +200 000 k).
- [x] Export Cesim de la situation initiale archivé et renommé (`Historique/tour_00_situation-initiale.xls`).
- [ ] Confirmer dans `Planning` que le tour d'entraînement est bien sans effet sur le tour 1.
- [ ] **Vérifier que la colonne Équipe (`Vert`) est renseignée avant chaque échéance** — elle était vide à
      11:30 (résultat prévu −319 857 k, −100 % de ventes).
- [ ] Vérifier l'écart de 29 000 k entre l'EBITDA du compte de résultat (−76 402) et celui du tableau de
      trésorerie (−47 402) du brouillon de Matthieu.

## Routine après chaque tour

- [ ] Télécharger l'export Cesim et le ranger en `Historique/tour_NN_resultats.xls`.
- [ ] Écrire `Historique/tour_NN_notes.md` : décisions prises, prévision vs réel, écart expliqué.
- [ ] Relever chez les 7 concurrents : prix par zone, fonctionnalités, publicité, usines achetées,
      sous-traitance, licences R&D, dette et dividendes, parts de marché par techno.
- [ ] Mettre à jour le bilan : gearing, trésorerie par zone, notation de crédit, ROCE vs 9 %,
      cours de l'action et TSR.
- [ ] Mettre à jour `CONTEXT.md` et `DECISIONS.md`, puis commit.

## Tour 1 officiel — ordre de priorité

### 1. Cadrage
- [ ] Confirmer l'échéance dans `Planning` et le critère de notation (TSR par défaut).
- [ ] Localiser la saisie des **prix de transfert** (page `Logistique` ou `Impôts`).

### 2. Prix — ne rien céder tant qu'on est en pénurie
- [ ] Conserver **280 USD / 2 000 RMB / 150 EUR** tant que la demande dépasse la capacité.
- [ ] Baisse de prix seulement s'il reste des unités invendues (page `Stocks`).

### 3. Demande — cohérente avec la capacité
- [ ] Croissance réaliste : USA **+17,5 %**, Asie **+27,5 %**, Europe **+8 %** (ne pas saisir 25 % partout).
- [ ] Part du marché **total** ≈ 11–13 % par zone, pas la part « dans la techno ».
- [ ] Servir d'abord le marché à la meilleure **marge nette par unité** : USA 202,6 > Asie 142,6 >
      Europe 120,1 USD aux prix par défaut.
- [ ] Ne pas déclarer 4× sa capacité : au-delà de ~4 400 k la déclaration n'ajoute rien et masque le diagnostic.

### 4. Capacité — le seul vrai levier risqué
- [ ] **Sous-traiter jusqu'à 1 000 k aux USA** (118,5 USD/unité pour un prix de 280 → 161 USD de marge).
- [ ] Commander une **usine** si la demande dépasse durablement la capacité (140 000 k, livrée au tour
      suivant, 3 129 k de frais fixes) ; l'usine asiatique (160 000 k) seulement si le fret vers l'Asie monte.
- [ ] Garder l'utilisation interne dans la zone 75–95 % (coût unitaire 77,4 USD à 95 %).

### 5. R&D et RH
- [ ] **Tech 2 en interne** (250 681 j-h restants, 25 000 j-h/tour) ; pas de licence Tech 2 avant ~40 % de
      couverture réseau.
- [ ] Licence de **fonctionnalités Tech 1** plutôt que licence de techno : vendable immédiatement.
- [ ] Formation remontée à **600 USD/mois** et départs annoncés réalistes (7 %) : la productivité R&D vient
      de la formation cumulée.
- [ ] 2 à 3 fonctionnalités maximum, et seulement si on n'est pas saturé (6 USD par unité vendue).

### 6. Marketing
- [ ] Jamais **0 de publicité en Asie** ; l'Europe seulement si on peut la livrer.
- [ ] Ciblage cohérent avec les prix pratiqués.

### 7. Logistique, impôts, finance
- [ ] Priorités de livraison = ordre de marge nette, renseignées par techno et par zone.
- [ ] **Prix de transfert** entre 1 et 2 (USA 35 % / Asie 15 % / Europe 31 %).
- [ ] Lever de la **dette long terme** si le résultat est négatif : le tour d'entraînement a fait fondre la
      trésorerie de 109 587 à 15 141 k sans aucune marge de manœuvre.
- [ ] Trésorerie > 2 000 k USD par zone ; dividende seulement si le cash le permet.

### 8. Clôture
- [ ] Relire `Liste des décisions` et **enregistrer la colonne Équipe** avant l'échéance.
- [ ] Consigner les écarts constatés dans `CONTEXT.md`.

## Rôles
- [ ] Répartir : demande/production, R&D/RH, marketing, finance/impôts, saisie et enregistrement final.

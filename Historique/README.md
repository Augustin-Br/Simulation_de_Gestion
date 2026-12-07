# Historique des tours

Ce dossier garde la trace de chaque tour : ce qu'on a décidé, ce que ça a produit, ce qu'on en a appris.
Il sert à deux choses : ne pas refaire deux fois la même erreur, et lire les stratégies des autres équipes.

## Convention de nommage

| Fichier | Contenu |
|---|---|
| `tour_NN_situation-initiale.xls` | export Cesim de la situation de départ (tour 0), les 8 équipes à l'identique |
| `tour_NN_resultats.xls` | export Cesim « Résultats du tour » après la clôture du tour NN |
| `tour_NN_notes.md` | décisions prises, chiffres clés, stratégies des concurrents, leçon à retenir |

`NN` sur deux chiffres : `00` = situation initiale et tour d'entraînement, `01` = tour 1 officiel, etc.

| Tour | Notes | Export | Synthèse |
|---|---|---|---|
| 00 (entraînement) | `tour_00_notes.md` | `tour_00_situation-initiale.xls`, `tour_00_resultats.xls` | 8ᵉ/8 — 540 000 k de licences |
| 01 | `tour_01_notes.md` | `tour_01_resultats.xls` | **1ᵉʳ/8** — TSR 77 %, cours 202 USD |

## Ce que contient l'export Cesim

Une seule feuille, une colonne par équipe (`Vert`, `Rouge`, `Bleu`, `Orange`, `Gris`, `Ocre`, `Rose`,
`Marine`), et dans l'ordre : compte de résultat global, bilan global, compte de résultat et bilan par zone
(USA, Asie, Europe), flux de trésorerie, ratios et notation de crédit, détails du marché (parts et prix par
techno et par zone), rapport RH, détails de production, logistique, rapport de coûts, répartition de la
marge par techno et par zone, création de valeur.

C'est donc la source pour reconstituer la stratégie de chaque concurrent : prix par zone, fonctionnalités,
publicité, capacité et usines achetées, licences R&D, dette et dividendes, parts de marché par techno.

## Ce qu'on relève à chaque tour

1. **Résultat net et EBITDA** par équipe, et l'écart avec notre prévisionnel.
2. **Parts de marché par techno et par zone** : qui gagne du terrain, sur quel marché.
3. **Prix pratiqués** par les concurrents, zone par zone : c'est ce qui explique les parts.
4. **Fonctionnalités installées** : 2 = −11 % de demande, 4 = +17 % (voir la capture
   `Captures_plateforme/effets-sur-la-demande-tech1.png`).
5. **Capacité** : nombre d'usines, utilisation, sous-traitance, stocks. L'industrie est en pénurie, celui qui
   a la capacité prend les ventes — mais un stock invendu coûte 9 % de coût du capital + 10 USD/unité.
6. **Bilan** : gearing, trésorerie par zone, notation de crédit, dette court terme « imprévue » (signe d'une
   mauvaise planification chez le concurrent).
7. **Cours de l'action et TSR** : le classement final se joue là, pas sur le résultat net.

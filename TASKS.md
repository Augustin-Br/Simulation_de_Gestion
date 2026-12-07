# Répartition des tâches

## Tour en cours = TOUR DE TEST (risque maximal, résultats non comptés)

Objectif : acheter de l'information, pas du résultat. Un levier par zone pour obtenir trois points de
mesure exploitables aux tours officiels.

- [ ] **Vérifier dans `Planning` que le tour est bien un essai** avant de dépenser : si le tour compte,
      basculer sur le plan « tour officiel » plus bas.
- [ ] Ne rien laisser par défaut, **enregistrer la colonne Équipe** (un tour non enregistré ne teste rien).

### Le protocole : un levier par zone
- [ ] **Asie = test prix.** Prix 2 000 → **1 600 RMB (−20 %)**, pub inchangée, Tech 1 seulement.
      Part visée **17,5 %** (1 800 k sur 10 260 k). Mesure : élasticité prix sur le marché le plus sensible.
- [ ] **Europe = test fonctionnalités + alerte Tech 2.** Tech 1 poussée à **3 fonctionnalités**, prix
      maintenu à 150 EUR, pub en hausse modérée. Part visée **13,6 %** (2 400 k sur 17 620 k).
      Mesure : sensibilité aux fonctionnalités, et effet réel de l'alerte Tecno Analytics.
- [ ] **USA = test publicité.** Pub 5 580 → **12 000 k USD** (≈ ×2), prix maintenu à 280 USD.
      Part visée **14,7 %** (2 500 k sur 16 960 k). Mesure : rendement de la pub sur le marché domestique.

### Les paris coûteux (c'est le but)
- [ ] **Licence Tech 2** : disponibilité immédiate → lancement Tech 2 en **Europe uniquement**, petite part
      (2–3 %), pour voir si la demande s'effondre malgré l'alerte. C'est l'information la plus utile du tour.
- [ ] **Usine en Asie** (160 000 k USD, en service au tour suivant) : teste le flux d'investissement et
      prépare la production asiatique. Achat **uniquement si** le tour est confirmé comme essai.
- [ ] **Sous-traitance 1 000 k aux USA** (plafond, 118,5 USD/unité) : teste le coût réel et la perte
      d'effet d'apprentissage.
- [ ] **Recrutement massif d'ingénieurs** + formation à **600 USD/mois** : teste le coût et le délai de
      montée en charge de la R&D.
- [ ] R&D interne : j-h du tour sur la **3ᵉ fonctionnalité Tech 1** + amorce **Tech 3** (525 642 j-h, hors
      de portée en 7 tours — on mesure juste le rythme).

### Le test de pénurie (volontaire)
- [ ] Demande totale visée **6 700 k** pour une offre de **5 400 k** (4 400 k interne + 1 000 k
      sous-traité) : on veut voir comment le système répartit la pénurie.
- [ ] **Priorités de livraison** : Europe 1ʳᵉ, USA 2ᵉ, Asie 3ᵉ. Mesure : les ventes perdues tombent-elles
      bien sur la zone servie en dernier ?

### Finance du test
- [ ] Financer par **dette long terme** (7 % effectif) plutôt que court terme (8 %) ; garder
      **> 2 000 k USD par zone** de trésorerie.
- [ ] **Aucun dividende, aucun rachat** ce tour : le cash part dans les paris.
- [ ] **Prix de transfert** au maximum autorisé (**2,0**) : teste le gain fiscal USA 35 % → Asie 15 %.
- [ ] Relever à la fin du tour : demande réelle vs saisie par zone, ventes perdues, cours de l'action,
      marge par produit, coût unitaire réel. C'est la matière des tours officiels.

## Plan « tour officiel » (à réactiver dès que les résultats comptent)

### 1. Cadrage
- [ ] Confirmer l'échéance dans `Planning` et le critère de notation (TSR par défaut).
- [ ] Localiser la saisie des **prix de transfert** (page `Logistique` ou `Impôts`).

### 2. Demande
- [ ] Croissance médiane : USA **+17,5 %**, Asie **+27,5 %**, Europe **+8 %** → marchés ≈ **16 960 k**,
      **10 260 k**, **17 620 k**.
- [ ] Volumes : **1 900 k USA**, **1 000 k Asie**, **2 000 k Europe** (l'Europe est le gisement : 1 225 k
      de demande non servie au dernier tour).
- [ ] Convertir en part du marché **total** : ≈ 11,2 % / 9,7 % / 11,4 %. Ne jamais saisir la part « dans la
      techno ».
- [ ] Asie : ne pas dépasser la part actuelle (tarif +5 USD, alerte Tech 2).

### 3. Production
- [ ] Rester à **8 usines** (4 400 k) : industrie en surcapacité, usine livrée au tour suivant.
- [ ] **4 000–4 200 k** en interne (utilisation 91–95 %) + **≤ 500 k** de sous-traitance pour le pic
      européen (arbitrer avec la courbe d'apprentissage).
- [ ] 4 technologies productibles au maximum ; achat d'usine décidé au tour 2 sur les parts réelles.

### 4. R&D et RH
- [ ] **Tech 2 en interne** (250 681 j-h, ~13 % fait) : seule techno atteignable en 7 tours sans licence.
- [ ] Vérifier la **couverture réseau** Tech 2 avant de planifier le lancement commercial.
- [ ] 50 000 j-h du tour : Tech 2 + 1 fonctionnalité Tech 1. Formation à 600 USD/mois, rotation < 10–12 %.

### 5. Marketing
- [ ] Prix compétitif surtout en **Asie** (sensibilité prix), fonctionnalités surtout en **Europe**.
- [ ] Tech 2 : pas de lancement massif Europe/Asie avant d'avoir mesuré l'alerte Tecno Analytics.
- [ ] Ciblage cohérent avec les prix pratiqués.

### 6. Logistique, impôts, finance
- [ ] Priorités de livraison renseignées (Europe en tête : 12 USD de fret + douane depuis les USA).
- [ ] Prix de transfert entre 1 et 2 pour absorber les pertes reportables (USA 35 / Asie 15 / Europe 31).
- [ ] Trésorerie > 2 000 k USD par zone, pas de découvert. Dividende seulement si le cash le permet.
      Point de départ du TSR : cours 114,29 USD.

### 7. Clôture
- [ ] Relire `Liste des décisions` et **enregistrer la colonne Équipe** avant l'échéance.
- [ ] Consigner les choix retenus dans `DECISIONS.md` et les écarts dans `CONTEXT.md`.

## Rôles
- [ ] Répartir : demande/production, R&D/RH, marketing, finance/impôts, saisie et enregistrement final.

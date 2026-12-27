# 📈 Modélisation Économétrique de l'Indice MASI sous EViews (ARDL & VAR)

## 🎯 Objectif de l'Étude
Analyse empirique de la dynamique de la Bourse de Casablanca (**indice MASI**) face aux fluctuations des variables macroéconomiques et externes : taux de change (**EUR/MAD**), cours du pétrole (**Brent**) et masse monétaire (**M3**) sur la période **2011M01 – 2025M12** (180 observations mensuelles).

---

## 🛠️ Méthodologie & Outils Mobilisés (EViews)
* **Transformation & Stationnarité :** Passage en logarithmes (`LMASI`, `LEURMAD`, `LBRENT`, `LM3`), différenciation première (`DLMASI`, `DLBRENT`, `DLM3`) et tests de racine unitaire.
* **Modélisation ARDL (`EQ_ARDL`) :** Estimation autorégressive à retards échelonnés pour analyser les élasticités de court terme et la dynamique d'ajustement.
* **Modélisation Vectorielle Autoregressive (`VAR_MAROC`) :** Estimation multivariée, analyse des fonctions de réponse impulsionnelle (IRF), tests de causalité et décomposition de la variance.

---

## 🖼️ Aperçu des Résultats Économétriques

### 1. Estimation du Modèle VAR (`VAR_MAROC`)
![Modèle VAR](Modèle_Var.png)

### 2. Synthèse Graphique du Modèle VAR
![Résumé Graphique VAR](Résumé_Graph_Var.png)

### 3. Analyse Graphique Complète
![Graphique Complète VAR](graph_complète_Var.png)

👤 **Auteure :** Finonsoude Aryelle AIDEDJI – Étudiante en Master 2 Innovation et Gouvernance Financière (FSJES Agdal, Rabat).

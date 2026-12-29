# 📊 Projet de Synthèse BI – Learning Analytics (BEBRAS)

Conception et réalisation d'un **Data Warehouse (Lakehouse)** et d'un tableau de bord décisionnel pour analyser les performances des élèves, leurs compétences (Pensée Informatique & Raisonnement Scientifique) et l'impact de la connectivité numérique des établissements lors de la campagne **BEBRAS / CASTOR 2018**.

---

## 🎯 Objectifs du projet
* Centraliser et fiabiliser les 3 sources de données dispersées (`fichier_merged`, `Score_par_competenceFinal`, `df_couverture`).
* Concevoir un modèle dimensionnel unique en **constellation de faits** (4 tables de faits et 7 dimensions).
* Offrir un rapport **Power BI** interactif adapté à 4 profils de décideurs :
  1. **Responsable national** (vue globale, régions, évolution)
  2. **Directeur d'établissement** (benchmarking vs national, compétences)
  3. **Expert pédagogique** (difficulté des exercices, compétences CT & SR)
  4. **Responsable numérique** (connectivité, couverture 4G, zones fragiles)[cite: 3, 5, 6, 13, 15]

---

## 🛠️ Technologies utilisées
* **Ingénierie des données** : Databricks, PySpark, Spark SQL, Delta Lake (Architecture Médaillon : Bronze / Silver / Gold)
* **Visualisation & BI** : Power BI Desktop, Power Query, DAX[cite: 3, 13, 23]

---

## 🏗️ Architecture des données
1. **Bronze** : Ingestion brute des 3 fichiers CSV (72 224 lignes pour les scores par exercice, 6 904 pour les compétences, 196 pour la connectivité) et normalisation des noms de colonnes.
2. **Silver** : Typage numérique, suppression des lignes parasites/incomplètes, déduplication `(candidat, task)` et rapprochement des identifiants en notation scientifique (`key15`).
3. **Gold** : Modèle en constellation exporté pour Power BI (`bebras_gold.zip`) :
   * **Faits** : `fact_score_task` (72 186 lignes), `fact_competence` (62 118 lignes), `fact_equipe` (4 305 lignes), `fact_connectivite` (189 lignes).
   * **Dimensions** : `dim_etablissement`, `dim_geographie`, `dim_equipe`, `dim_candidat`, `dim_task`, `dim_competence`, `dim_temps`.[cite: 2, 13, 15]

---

## 🚀 Installation & Exécution
1. Importer les 3 fichiers CSV sources dans le volume Databricks : `/Volumes/workspace/bebras/raw/`.
2. Exécuter le notebook `01_bronze.ipynb` pour générer les tables Delta (Bronze, Silver, Gold) et l'archive CSV `/Volumes/workspace/bebras/raw/bebras_gold.zip`.
3. Ouvrir `BEBRAS_Rapport.pbix` dans **Power BI Desktop** et actualiser la source de données vers le dossier exporté.[cite: 1, 2, 13]

---

## 📁 Structure du projet
* `01_bronze.ipynb` : Pipeline ETL complet (PySpark / Delta Lake).
* `BEBRAS_Rapport.pbix` : Tableau de bord Power BI interactif.
* `livrable1 (1).pdf` : Cahier des charges décisionnel (KPI, BR, questions).
* `livrable_2.pdf` : Conception du Data Warehouse (schéma, dictionnaire, règles qualité).[cite: 1, 2, 3, 11]

---


* **Module** : Business Intelligence — **Classe** : II3-GL (2026-2027)[cite: 3, 23]

# PowerBI-Sales-Analytics
├── Data/                  <-- Optionnel : Les fichiers Excel/CSV sources (si autorisés)
├── Reports/               <-- Ton fichier final .pbix (ex: Dashboard_VanArsdel.pbix)
├── Screenshots/           <-- Captures d'écran de ton tableau de bord (très important !)
└── README.md              <-- La vitrine de ton projet (voir modèle ci-dessous)


# 📊 Business Intelligence - Analyse des Ventes Internationales (VanArsdel)

## Description du Projet
Ce projet a été réalisé dans le cadre d'un projet personnel. L'objectif est de concevoir une solution d'informatique décisionnelle (BI) complète pour analyser les performances commerciales et les parts de marché mondiales (sur 7 pays) de l'entreprise fictive *VanArsdel*, afin d'apporter des insights stratégiques au Directeur Marketing (CMO).

---

## Compétences & Technologies Clés
* **Outil principal :** Microsoft Power BI Desktop
* **ETL (Extract, Transform, Load) :** Power Query (M language)
* **Modélisation :** Schéma en étoile, relations entre tables de faits et de dimensions
* **Calculs :** Langage DAX (Mesures calculées, indicateurs de croissance)
* **Data Visualization :** Création de visuels dynamiques, thèmes personnalisés, fonctionnalités de Drill-down et Signets (Bookmarks).

---

##  Architecture et Étapes du Projet

### 1. Ingestion et Préparation des Données (ETL)
* Connexion à des sources de données hétérogènes (Fichiers Excel complexes et dossiers contenant des fichiers CSV internationaux).
* Nettoyage des données sous **Power Query** : traitement des valeurs manquantes (`null`), correction et harmonisation des types (ex. codes postaux, formats de dates), et pivotement des tables.

### 2. Modélisation des Données
* Conception d'un modèle relationnel propre connecté à des tables de dimensions (Produit, Géographie, Fabricant) et une table de faits (Ventes).

### 3. Visualisation & Analyse Dynamique
* Création de visuels interactifs et KPI majeurs (Revenus, Évolution des parts de marché `% Growth`).
* Implémentation de filtres avancés par fabricant (avec intégration de logos), de **mise en forme conditionnelle** pour identifier rapidement les zones de croissance, et de navigation par **Signets**.
* Configuration du **Drill-down** pour permettre une analyse granulaire (passer d'une vue globale par pays à une vue détaillée par État/Région).

---

## 📈 Aperçu du Tableau de Bord

![Capture d'écran du Dashboard](./"F:\Projet DATA\Attendee\Attendee\Data\Dashboard.png")


## 🚀 Comment utiliser ce dépôt ?
1. Clonez le dépôt : `git clone https://github.com/VOTRE_PSEUDO/PowerBI-Sales-Analytics.git`
2. Ouvrez le fichier situé dans `/Reports/Dashboard_VanArsdel.pbix` à l'aide de **Power BI Desktop**.

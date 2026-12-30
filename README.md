# LEKOUNDA.BOUMY.ALAIN
Portfolio.statisticien.data analyste
# Lekounda Boumy alain Kendrick

**Statisticien · Data Analyst · Consultant statistique freelance** | Gabon 🇬🇦

Je transforme des données, parfois incomplètes ou incohérentes, en informations utiles à la décision, grâce aux méthodes statistiques et aux outils numériques.



## À propos

Actuellement en DUT Statistique, Probabilités et Actuariat (spécialisation en statistique appliquée), je travaille sur l’analyse, le traitement et la modélisation des données. J’associe rigueur statistique, programmation et interprétation claire pour des décideurs non spécialistes.

---

## Projet phare : suivi statistique du secteur hôtelier

**Contexte :** travaux statistiques sur les établissements hôteliers, dans le cadre d’une mission liée au ministère du Tourisme.

### 1. La demande et le problème rencontré

La demande initiale était d’analyser les données d’hôtels. L’examen a porté sur trois établissements et a montré que l’analyse seule ne suffisait pas :

- des informations manquantes (par exemple les charges d’un établissement sur toute l’année) ;
- des périodes différentes d’un établissement à l’autre ;
- des définitions non harmonisées (« client », « unité louée ») ;
- des valeurs peu plausibles ou contradictoires ;
- des tableaux conçus pour la lecture, peu adaptés au traitement.

J’ai donc élargi le travail : **analyser, mais aussi améliorer la façon de collecter et d’organiser les données.**

### 2. Démarche

```mermaid
flowchart LR
  A[Audit des données] --> B[Analyse statistique]
  B --> C[Fiche de collecte]
  C --> D[Formulaire en ligne]
  D --> E[Export Excel]
  E --> F[Conversion en lignes]
  F --> G[Analyses]
```

### 3. Audit de la qualité des données

| Contrôle | Ce qu’il permet de repérer |
|---|---|
| Valeurs manquantes et doublons | Données absentes ou comptées deux fois |
| Nuitées comparées aux clients | Moins de nuitées que de clients |
| Recettes comparées aux tarifs | Chiffre d’affaires incohérent avec les prix affichés |
| Charges comparées aux recettes | Mois déficitaires à expliquer |
| Taux d’occupation | Valeurs anormalement faibles |
| Capacité | Variations du nombre d’unités à justifier |

Une anomalie n’est pas une preuve d’erreur : c’est un point à vérifier auprès de l’établissement.

### 4. Analyse statistique avec R

- **Indicateurs :** taux d’occupation, prix moyen par unité louée, revenu par unité disponible, marge brute.
- **Description :** moyenne, médiane, écart-type, minimum et maximum.
- **Liens entre variables :** corrélations de Pearson et de Spearman, khi-deux, test exact de Fisher.
- **Comparaisons :** ANOVA de Welch, Kruskal-Wallis, Wilcoxon apparié.
- **Modélisation :** régressions linéaires.
- **Restitution :** 8 graphiques, un classeur Excel et un rapport Word interprété.

**Limites :** trois établissements seulement, peu de mois et des données non auditées. Les résultats sont exploratoires et ne représentent pas le secteur.

### 5. Solution de collecte proposée

- **Fiche annuelle** portant sur l’année écoulée (N-1) : établissement, capacité, tarifs, personnel, activité mensuelle, recettes, charges et clientèle par nationalité.
- **Formulaire KoboToolbox** accessible par un simple lien, avec réponses obligatoires et blocage de certaines saisies impossibles.
- **Base unique** : toutes les réponses sont réunies sans recopier les fichiers un par un.

### 6. Convertisseur Excel

L’export du formulaire plaçait chaque établissement sur une seule ligne de plusieurs centaines de colonnes. Un outil **HTML / JavaScript** le réorganise en trois feuilles :

| Feuille | Organisation |
|---|---|
| Établissements | Une ligne par information |
| Mois | Une ligne par établissement et par mois |
| Clients | Une ligne par établissement, mois et pays |

L’outil fonctionne dans le navigateur, sans envoyer les données sur internet. Il retire les colonnes techniques et écarte les réponses en double.

**Test de charge :** un fichier simulé de 500 établissements (avec 10 doublons) a produit 6 000 lignes mensuelles.

### 7. État d’avancement

| Élément | Statut |
|---|---|
| Analyse exploratoire et rapport | Réalisés |
| Formulaire et convertisseur | Prototypes testés avec des données d’essai |
| Essai avec des établissements | À réaliser |
| Validation institutionnelle | En attente |
| Guide destiné aux hôtels | À rédiger |

**Outils du projet :** R, Excel, KoboToolbox, Python (préparation de fichiers), HTML / JavaScript. les essais sur poste et les choix de collecte ont été conduits par moi.

*Les noms, données et fichiers des établissements sont confidentiels et ne sont pas publiés.*


## Autres projets

### DATA FORMATION K — plateforme de formation
Environnement numérique d’apprentissage de Python, R, Excel, Power BI et de l’analyse de données. Conçu avec Google AI Studio. **En développement.**


## Compétences

| Domaine | Compétences |
|---|---|
| Statistique | Descriptive, inférentielle, probabilités, enquêtes, rapports |
| Programmation | R, Python (NumPy, pandas),  
| Données | Excel, KoboToolbox, contrôle de qualité |
| Outils | RStudio, Jupyter Notebook, Power BI, Git / GitHub |

## Services

- Analyse et traitement de données
- Analyse statistique d’enquêtes
- Tableaux de bord et rapports interprétés
- Accompagnement et initiation aux outils d’analyse

## En cours d’approfondissement

Data science et machine learning · Économétrie et séries temporelles · Simulation de Monte-Carlo · Analyse prédictive · Business intelligence

## Contact

- **E-mail :** Alain.k12@icloud.com
- **LinkedIn :** LEKOUNDA boumy MBOUMBA Alain laury k

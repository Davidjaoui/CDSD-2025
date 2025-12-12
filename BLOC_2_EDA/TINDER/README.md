# Projet Tinder - Analyse de données

## Description du projet
Ce projet consiste à analyser un dataset de rencontres rapides ("Speed Dating") afin de comprendre les facteurs influençant la réussite des matchs.  
L'objectif est de réaliser une **exploration de données (EDA)** approfondie et d'analyser différents axes : âge, genre, objectifs des rencontres, secteur professionnel, attributs personnels et réciprocité des décisions.

---

## Contenu du projet

- **Dataset :** `Speed+Dating+Data.csv`  
- **Technologies utilisées :**
  - Python 3
  - Pandas
  - Plotly Express & Graph Objects
  - Matplotlib
  - Seaborn
- **Notions abordées :**
  - Nettoyage et transformation des données
  - Visualisation et exploration de données
  - Analyse des corrélations entre variables et succès des rencontres

---

## Étapes de l'analyse

### 1. Préparation des données
- Importation des bibliothèques et du dataset
- Visualisation générale (`shape`, `info()`, `head()`)
- Suppression des colonnes avec plus de 75% de valeurs manquantes
- Vérification et traitement des valeurs manquantes restantes
- Conversion des variables catégorielles :
  - `gender` : Hommes / Femmes
  - `match` : Oui / Non
  - `goal` : Objectifs des rencontres
  - `samerace` : Oui / Non

### 2. Analyse descriptive
- **Répartition par genre :** nombre de participants masculins et féminins presque équivalent
- **Proportion de matchs :** moins de 17% des rencontres aboutissent à un match
- **Distribution des âges :** Femmes 23-27 ans, Hommes 27-30 ans
- **Objectifs des rencontres :** quelques objectifs dominants identifiés

### 3. Analyse par axes

#### Axe 1 : Différence d’âge
- Variable `age_diff` = âge partenaire - âge 
- Taux de match maximal pour différence d’âge proche de zéro (±2 ans)
- La différence d’âge n’est pas un facteur déterminant

#### Axe 2 : Ordre des rencontres
- Les premiers rendez-vous ont un taux de match plus élevé
- Le taux diminue progressivement avec le nombre de rencontres
- Conclusion : l’ordre des rencontres influence la probabilité de match

#### Axe 3 : Même ethnie (race)
- Le fait d’appartenir à la même ethnie n’a pas d’impact significatif sur les matchs

#### Axe 4 : Secteur professionnel
- Variable `common_career` = même secteur professionnel ou non
- Taux de match similaire indépendamment du secteur professionnel

#### Axe 5 : Attributs personnels
- Variables : Attractivité, Sincérité, Intelligence, Fun, Humour, Ambition, Intérêts partagés
- Pour les hommes : Sincérité > Intelligence > Attractivité > Humour > Ambition > Partage d’intérêts
- Pour les femmes : Humour > Intelligence > Ambition > Sincérité > Partage d’intérêts
- Aucun attribut ne domine complètement

#### Axe 6 : Réciprocité des décisions
- Comparaison décisions personnelles (`dec`) vs décisions du partenaire (`dec_o`)
- Les combinaisons de décisions influencent fortement la probabilité de match

---

## Conclusions générales
- L’ordre des rencontres et la réciprocité des décisions influencent le succès des matchs.
- La différence d’âge, la même race ou le secteur professionnel commun ont un impact limité.
- Les attributs personnels influencent légèrement la réussite des matchs, mais aucun critère n’est déterminant seul.
- L’analyse met en avant l’importance de facteurs comportementaux et contextuels.

---

## Instructions pour reproduire l'analyse
1. Cloner le repository ou télécharger le notebook.
2. Placer le dataset `Speed+Dating+Data.csv` dans le répertoire indiqué.
3. Installer les dépendances Python :  
```bash
pip install pandas matplotlib seaborn plotly

## 👨‍💻 Auteur

Projet réalisé dans le cadre du **Bootcamp Data Fullstack – Jedha**.
Auteur : David Jaoui

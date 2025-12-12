#  Analyse de la mise en place d'un délai d'attente entre 2 locations et prédiction tarifaire par API

## 🧠 Objectif

Ce projet vise à analyser les locations de véhicules faites par le site Get Around afin de décider de la mise en place d'un délai supplémentaire entre deux locations pour éviter les conflits en cas de retard. Il vise également à proposer une API de prédiction de prix en fonction des tarifs pratiqués précédemment.
Ce projet inclue un dashboard, une API et sa documentation.

---

## Lien dashboard : https://huggingface.co/spaces/DavidJyes/getaround_dashboard 

## Lien API : https://huggingface.co/spaces/DavidJyes/getaround-api

## Lien documentation API : https://DavidJyes-getaround-api.hf.space/redoc 
remplace mais ne marche pas #https://djohell-get-around-api.hf.space/redoc#


## 🗂️ Données utilisées

### 🔸 Locations Get Around EDA avec retards sans modèle prédictif 
- Source : Base de données fournies par **Jedha** dans le dossier **datas**
- Dataset de 21 310 locations
- Variables :
  - rental_id
  - car_id
  - check-in_type
  - state
  - delay_at_checkout_in_minutes
  - previous_ended_rental_id
  - time_delta_with_previous_rental_in_minutes

### 🔸 Données de locations pour EDA, choix du modèle prédictif et création d'une API
- Source : Base de données fournies par **Jedha** dans le dossier **datas**
- Données de 4 843 locations de véhicules
- Variables :
  - model_key
  - mileage
  - engine_power
  - fuel
  - paint_color
  - car_type
  - plusieurs options booléennes
    - rental_price_per_day est la **target**

---

## ⚙️ Modélisation

### 📌 Problématique
> Estimer le **prix d'une location en fonction des différentes variables présentes dans le dataset**

### 🔍 Modèle principal
- **XGBoost Regressor Randomized Search CV**
- Pipeline de traitement avec :
  - Conversion des colonnes booléennes en integer
  - Standardisation pour les numériques (`StandardScaler`)
  - Encoding pour les categorical (`OneHotEncoder`)
- Apprentissage supervisé à partir de :
  - `price_rental_per_day` = déterminatin du prix de location
  
---

## 🗺️ Visualisation

### Diagramme en bar
- Affichage des poids appliqués par le modèle

---

## 📊 Évaluation

- **Prix de référence de location** : ~120.11 dollars
- **R2 Test** : ~0.77
- **R2 Train** : ~0.93
- **MAE Train** : ~5.94
- **MAE Test** : ~10.25

---

## 👤 Auteur

- David Jaoui
- Développé avec Python, Scikit-learn, XGBoost, Lifelines, Plotly

---





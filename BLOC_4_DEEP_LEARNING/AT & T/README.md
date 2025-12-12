# 📱 Projet AT&T – Détection de SMS Spam

## 📌 Contexte

**AT&T**, géant mondial des télécommunications, souhaite protéger ses utilisateurs contre les SMS indésirables (SPAM).
Jusqu’ici, la détection se faisait manuellement. L’objectif est de développer un **modèle automatique** capable de classer un SMS en **ham (légitime)** ou **spam**.

---

## 🎯 Objectifs

* Prétraiter et transformer les SMS en données exploitables pour le Machine Learning / Deep Learning
* Construire et comparer deux modèles :

  * Un modèle simple basé sur **fonction de perte pour probleme binaire (BCEWithLogitsLoss)**
  * Un modèle avancé via **apprentissage par transfert (BERT-tiny)**
  
* Évaluer les performances avec des métriques adaptées (accuracy, recall, precision, F1-score, matrice de confusion)
* Recommander le modèle le plus robuste pour une mise en production

---

## 🛠️ Stack technique

* **Python** (pandas, numpy, matplotlib, seaborn)
* **PyTorch** pour la construction des modèles Deep Learning
* **Transformers (HuggingFace)** pour le modèle DistilBERT
* **tiktoken** pour la tokenisation
* **scikit-learn** pour l’évaluation (métriques, matrices de confusion)

---

## 🔄 Pipeline analytique

1. **Prétraitement du texte**

   * Tokenisation avec `tiktoken`
   * Padding des séquences (longueur max = 30 tokens)
   * Visualisation de la distribution des longueurs avant/après padding (boxplot)

2. **Modèle baseline : réseau de neurones simple**

   * Embedding → Moyenne (pooling) → Fully Connected → Prédiction binaire
   * Entraînement avec descente de gradient mini-batch

3. **Modèle avancé : DistilBERT**

   * Chargement du modèle pré-entraîné `distilbert-base-uncased`
   * Gel des couches du backbone (≈ 66M paramètres gelés)
   * Fine-tuning uniquement de la tête de classification (≈ 592k paramètres entraînés)

4. **Évaluation**

   * **Accuracy** : proportion de prédictions correctes
   * **Recall** : capacité à détecter les vrais spams
   * **Precision** : fiabilité des prédictions spam
   * **F1-score** : équilibre précision/recall
   * Matrice de confusion pour comparer les modèles

---

## 📊 Résultats principaux

* **Modèle baseline** : bonne précision, mais laisse passer davantage de spams
* **DistilBERT** : légèrement moins précis, mais **beaucoup plus efficace pour détecter les spams (Recall élevé)**
* **Conclusion** : DistilBERT est **le modèle le plus robuste pour une mise en production**, à condition d’accepter quelques faux positifs

---

## 🚀 Recommandations

* Déployer **DistilBERT** pour protéger efficacement les utilisateurs
* Prévoir une **mise à jour régulière** du modèle avec de nouvelles données de SMS pour maintenir ses performances
* Envisager une **interface de monitoring** pour suivre le taux de faux positifs et ajuster les seuils de détection

---

## 👨‍💻 Auteur

Projet réalisé dans le cadre du **Bootcamp Data Fullstack – Jedha**.
Auteur : David Jaoui

---

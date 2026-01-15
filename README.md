# Détection de la Fraude du Miel par Intelligence Artificielle

Stage de recherche et développement axé sur l'application de l'intelligence artificielle et de la spectroscopie VIS-NIR pour la détection non destructive de l'adultération du miel.

📋 Table des Matières
Aperçu

Fonctionnalités

Structure du Projet

Installation

Utilisation

Résultats

Dataset

Références

Aperçu
Ce projet développe une méthode innovante pour :

Classifier l'origine botanique du miel (12 variétés)

Détecter l'adultération par sirop de sucre (0% à 50%)

Valider l'authenticité en temps réel et de manière non destructive

Technologies utilisées :

Spectroscopie VIS-NIR (400-1000 nm)

Prétraitement spectral avancé (MSC + Savitzky-Golay)

Modèles d'apprentissage automatique (Random Forest, SVM, PLS-DA)

Deep Learning (RNN Bi-LSTM)


✨ Fonctionnalités
🔬 Pipeline de Prétraitement
Correction MSC (Multiplicative Scatter Correction)

Filtrage Savitzky-Golay (fenêtre=11, ordre=2, dérivée=1)

Standardisation des spectres

Sélection automatique des longueurs d'onde discriminantes


🤖 Modèles Implémentés
Modèle	Tâche	Performance	Temps
Random Forest	Classification botanique	100% accuracy	45s
SVM (RBF)	Détection d'adultération	99.3-100% accuracy	28s
PLS-DA	Analyse chimiométrique	83.2% accuracy	12s
RNN Bi-LSTM	Modélisation séquentielle	97.5% accuracy	2m15s
KNN	Classification rapide	99.0% accuracy	8s


📊 Visualisations
Score plots PLS-DA 2D/3D

Matrices de confusion interactives

Courbes spectrales comparatives

Importance des caractéristiques (feature importance)

## 📁 Structure
- `notebooks/` : Notebooks Colab/Jupyter
- `notebooks/` : Scripts Python réutilisables
- `data/` : Informations sur le dataset


📊 Dataset
Source
Nom : Hyperspectral Imaging Adulterated Honey Dataset

Auteurs : Phillips et al. (2021)

DOI : 10.17608/k6.auckland.16441686

Caractéristiques
Échantillons : 8,675 spectres

Longueurs d'onde : 128 (400-1000 nm)

Origines botaniques : 12 (Manuka, Clover, Kamahi, etc.)

Niveaux d'adultération : 0%, 5%, 10%, 25%, 50%


{
    'spectra': array[8675, 128],      # Données spectrales
    'botanical_class': array[8675],   # Classe botanique (0-11)
    'adulteration_level': array[8675],# Niveau d'adultération (0-5)
    'wavelengths': array[128],        # Longueurs d'onde (nm)
    'metadata': dataframe             # Producteur, acquisition, etc.
}


📈 Résultats Clés
Classification Botanique
Random Forest : 100% de précision

Temps d'inférence : < 1 seconde par échantillon

Distinction parfaite entre 12 origines florales

Détection d'Adultération
Détection à 5% : 99.3% de précision

Détection à 50% : 100% de précision

Sensibilité : 0.995, Spécificité : 0.997

Insights Techniques
Configuration optimale : MSC + Savitzky-Golay (dérivée 1)

Bandes spectrales clés : 416, 557, 677, 925 nm

Modèle le plus robuste : SVM avec noyau RBF



👩‍💻 Auteur
Amal Lastak

Étudiante en 2ème année cycle d'ingénieur - École Nationale d'Intelligence Artificielle et Digitale

**Stage MAScIR** - Moroccan Foundation for Advanced Science, Innovation and Research  
**Centre** : Digitalisation & dispositifs micro-électroniques intelligents  
**Période** : 28/07/2025 au 28/09/2025  
**Encadrant** : M. Reda Rabie  

Période : 28/07/2025 au 28/09/2025

Contact :

📧 Email : lastak.amal@gmail.com

🔗 LinkedIn : Amal Lastak

🏢 Institution : MAScIR Foundation, UM6P, Benguerir, Maroc

## 🚀 Installation

```bash
git clone https://github.com/votre-username/detection-fraude-miel-ia.git
cd detection-fraude-miel-ia
pip install -r requirements.txt




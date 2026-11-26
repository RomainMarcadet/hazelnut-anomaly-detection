# Hazelnut — détection d’anomalies industrielles

**État du dépôt : cadrage de projet.** Ce dépôt contient actuellement un plan de travail, sans code d'entraînement, modèles ni résultats mesurés. Les étapes et livrables ci-dessous sont des objectifs, pas des réalisations publiées.

Projet Vision par Ordinateur – Détection d’Anomalies Industrielles
(MVTec AD)
Objectif général :
Réaliser un projet complet de vision par ordinateur orienté industrie :
- Chargement du dataset
- Entraînement de plusieurs modèles Deep Learning
- Évaluation et comparaison des modèles
- Visualisation des résultats
- Déploiement du meilleur modèle
Etape 1 – Données & Modèle de base
- Comprendre le problème de détection d’anomalies - Charger et
explorer le dataset Hazelnut (MVTec AD)
https://www.mvtec.com/company/research/datasets/mvtec-ad/downloads
- Implémenter un Autoencoder CNN simple
1. Télécharger et extraire le dataset Hazelnut.
2. Explorer la structure du dataset (train/good, test/good, test/crack, test/hole).
3. Implémenter un Dataset PyTorch personnalisé.
4. Construire un Autoencoder CNN
5. Entraîner le modèle uniquement sur les images 'good'.
6. Sauvegarder le modèle entraîné (.pt ou .pth).
Etape 2 – Comparaison de modèles & Évaluation
- Tester plusieurs modèles
- Évaluer les performances
- Choisir le meilleur modèle
1. Implémenter au moins deux modèles supplémentaires :
- Autoencoder profond( Autoencoder Deep)
- VAE (Variational Autoencoder)
2. Tester les modèles sur le jeu de test (good + defects).
3. Calculer les scores d’anomalie.
4. Évaluer avec les métriques :
- ROC-AUC
- Precision / Recall
5. Comparer les modèles dans un tableau.
6. Exporter les résultats en CSV.
Livrables :
- Comparaison chiffrée des modèles
- Fichier CSV pour Tableau
- Choix justifié du meilleur modèle

Les métriques : 

les 3 métriques :
ROC_AUC
Mean_Score (score moyen de reconstruction)
Std_Score (stabilité)
1) Fonction : Reconstruction error
2) Préparer les données test
X_test = images
y_test = labels
• 0 = normal (good)
• 1 = anomalie (crack, hole, print)
3) Métrique 1 — ROC / AUC
def compute_roc_auc(model, X_test, y_test)
4) Métrique 2 — Mean Score (qualité reconstruction)
def compute_mean_score(model, X_test, y_test):
5) Métrique 3 — Std Score (stabilité)
def compute_std_score(model, X_test, y_test):
6) Fonction d’évaluation globale
def evaluate_model(model, X_test, y_test):
7) Comparer les 3 modèles
8) Transformer en CSV (pour Tableau)

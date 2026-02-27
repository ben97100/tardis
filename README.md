TARDIS – Prédire l'Imprévisible

Bienvenue dans le projet TARDIS, une initiative du service Data Analyse de la SNCF pour améliorer la ponctualité des trains en France !

## Objectif du projet


Notre mission : analyser les retards historiques des trains, comprendre les causes, et développer un modèle de prédiction pour anticiper les retards à venir. Le but final est de proposer un tableau de bord interactif pour aider les voyageurs à mieux planifier leurs trajets.


## Structure du projet

- `tardis_eda.ipynb` : Nettoyage, exploration et préparation des données
- `cleaned_dataset.csv` : Jeu de données nettoyé, prêt pour la modélisation
- `tardis_model.ipynb` : Entraînement et évaluation du modèle de prédiction
- `model.pkl` ou `model.joblib` : Modèle entraîné sauvegardé
- `tardis_dashboard.py` : Tableau de bord interactif Streamlit
- `requirements.txt` : Liste des dépendances Python
- `README.md` : Ce fichier de documentation


## Installation

1. Clonez ce dépôt :
	```bash
	git clone git@github.com:EpitechBachelorPromo2028/B-DAT-200-RUN-2-1-tardis-1.git
	cd B-DAT-200-RUN-2-1-tardis-1
	```
2. Installez les dépendances :
	```bash
	pip install -r requirements.txt
	```


## Utilisation


### 1. Analyse exploratoire et nettoyage
Ouvrez `tardis_eda.ipynb` pour explorer et nettoyer les données. Le fichier nettoyé sera exporté sous le nom `cleaned_dataset.csv`.

### 2. Modélisation
Ouvrez `tardis_model.ipynb` pour entraîner et évaluer le modèle de prédiction des retards. Le modèle final sera sauvegardé pour être utilisé dans le dashboard.

### 3. Dashboard interactif
Lancez le tableau de bord Streamlit :
```bash
streamlit run tardis_dashboard.py
```
Vous pourrez explorer les statistiques, visualiser les retards et tester la prédiction en direct !



## Technologies utilisées
- Python (pandas, numpy, matplotlib, seaborn, scikit-learn, streamlit)
- Jupyter Notebook


## Auteurs
En collaboration avec :
- Benoît Maillot (pour le readme et le requirements)
- Quentin Payet(pour l'entrainement du model)
- Raphaël Payet(pour le cleaning)


## Licence
Projet à but pédagogique, non destiné à la production.
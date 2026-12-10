# Analyse des annonces d'hébergement (`stay_listings`)

## Contexte

Ce projet vise à explorer, nettoyer, enrichir et visualiser les données d'annonces d'hébergement courte durée afin d'analyser le positionnement tarifaire, la demande, les segments à fort potentiel et la dynamique d'inscription des hôtes.

## Source des données

- **Plateforme :** Kaggle — _What Makes an Airbnb Listing Sell Out? 10k Stays_
- **Lien :** https://www.kaggle.com/datasets/vedauv/what-makes-an-airbnb-listing-sell-out-10k-stays?resource=download&select=stay_listings.csv
- **Date d'extraction / consultation :** 09/12/2026
- **Licence :** CC0: Public Domain
- **Nature du jeu de données :** jeu de données synthétique généré en Python simulant des annonces de location courte durée sur 12 villes (10 000 lignes et 21 colonnes dans le fichier source).

## 5 questions métier

1. **Profil touristique :** comment évoluent les revenus annuels et les tarifs selon le profil touristique ?
2. **Ville et type de logement :** quelles différences de prix à la nuit et de capacité d'accueil observe-t-on selon la localisation et le type d'hébergement ?
3. **Tranches de prix et demande :** comment se répartissent les annonces selon les tranches tarifaires et quelle est la part de forte demande dans chaque tranche ?
4. **Dynamique temporelle :** quelle est la tendance hebdomadaire des inscriptions d'hôtes une fois lissée par une moyenne mobile sur 4 semaines ?
5. **Segments prioritaires :** quels profils ou segments combinent forte demande, capacité d'accueil adaptée et revenu annuel élevé ?

## Structure du dépôt

- `data/` : données brutes (`stay_listings.csv`, `referentiel_externe.csv`) et données nettoyées (`stay_listings_clean.csv`).
- `notebooks/` :
  - `01_exploration.ipynb` : exploration initiale des variables, types et valeurs manquantes.
  - `02_nettoyage.ipynb` : nettoyage, typage des colonnes (dont `date_inscription_hote`), jointure avec `referentiel_externe.csv` et export de `data/stay_listings_clean.csv`.
  - `03_analyse_visualisations.ipynb` : agrégations (`groupby`, `pivot_table`, `crosstab`, `pd.cut`), analyse temporelle (`resample`, `rolling`), export des 5 graphiques PNG, synthèse des 5 questions et limites.
- `figures/` : graphiques PNG générés (`dpi=150`, `bbox_inches="tight"`).
- `README.md` : documentation générale du projet.
- `requirements.txt` : versions exactes (`==`) des dépendances Python.

## Installation de l'environnement (`.venv`)

### Windows (Git Bash / PowerShell)

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
```

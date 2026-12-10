# Analyse des annonces d'hébergement (`stay_listings`)

## 1. Contexte et questions métier
Ce projet explore, nettoie, enrichit et analyse un jeu de données d'annonces de location courte durée sur 12 métropoles internationales afin de comprendre les écarts tarifaires, les facteurs de forte demande et la dynamique d'inscription des hôtes.

Cinq questions métier guident l'analyse :
1. **Profil touristique :** quels profils touristiques génèrent les revenus annuels médian et moyen les plus élevés, et quelle part de logements est positionnée en tarif premium ?
2. **Ville et type de logement :** comment varient le prix à la nuit et la capacité d'accueil selon la ville et le type de bien ?
3. **Tranches tarifaires et demande :** comment se répartissent les annonces selon les tranches de prix et quelle est la part de forte demande dans chaque tranche ?
4. **Dynamique temporelle :** comment évolue le volume d'inscriptions d'hôtes dans le temps et quelle tendance se dégage avec une moyenne mobile sur 4 semaines ?
5. **Segments prioritaires :** quels segments combinent forte demande, capacité d'accueil adaptée (≥ 4 personnes) et revenu annuel élevé ?

---

## 2. Source des données
- **Plateforme :** Kaggle — *What Makes an Airbnb Listing Sell Out? 10k Stays*
- **Lien :** https://www.kaggle.com/datasets/vedauv/what-makes-an-airbnb-listing-sell-out-10k-stays?resource=download&select=stay_listings.csv
- **Date d'extraction / consultation :** 09/12/2026
- **Licence :** CC0: Public Domain
- **Volumétrie :** jeu synthétique de 10 000 lignes × 21 colonnes (~909 Ko, inférieur au seuil de 50 Mo ; le fichier source `data/stay_listings.csv` est inclus dans le dépôt et reste intact).

---

## 3. Structure du dépôt et installation

```text
projet-analyse/
├── data/
│   ├── stay_listings.csv          # Données brutes (jamais modifiées)
│   ├── referentiel_externe.csv    # Table externe des 12 villes (pays, continent, profil)
│   └── stay_listings_clean.csv    # Base nettoyée et enrichie (10 000 × 26)
├── figures/                       # Graphiques PNG exportés (dpi=150)
├── notebooks/
│   ├── 01_exploration.ipynb       # 1. Audit brut
│   ├── 02_nettoyage.ipynb         # 2. Nettoyage, date, jointure et export
│   └── 03_analyse_visualisations.ipynb  # 3. Agrégations, temporel et graphiques
├── .gitignore
├── requirements.txt
└── README.md
```

### Installation de l'environnement (`.venv`)

**macOS / Linux :**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Windows (PowerShell) :**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Ordre d'exécution des notebooks
Sélectionner le kernel Python `.venv`, puis exécuter **Restart & Run All** dans l'ordre :
1. `notebooks/01_exploration.ipynb`
2. `notebooks/02_nettoyage.ipynb`
3. `notebooks/03_analyse_visualisations.ipynb`

---

## 4. Démarche de nettoyage et jointure (`02_nettoyage.ipynb`)
- **Valeurs manquantes et doublons :** 0 valeur manquante et 0 doublon détectés ; les **10 000 lignes** sont conservées.
- **Standardisation et typage :** suppression des espaces parasites (`.str.strip()`), conversion de `city` et `property_type` en `category`, et des indicateurs `superhost`, `instant_book` et `high_demand` en `bool`.
- **Contrôle des valeurs extrêmes (`1,5 × IQR`) :** aucune erreur physiquement impossible. Les tarifs élevés légitimes (327 annonces au-dessus de 196,50 USD/nuit, jusqu'à 414 USD/nuit) sont conservés et identifiés par `est_tarif_premium`.
- **Variable temporelle :** le fichier source ne contenant pas de colonne de date native, `date_inscription_hote` est reconstituée via `pd.to_datetime` à partir de `host_years` et d'une date de référence fixée au `2026-12-01` (couvrant du `2012-11-30` au `2026-09-19`).
- **Jointure externe contrôlée :** enrichissement via `pd.merge(..., on="city", how="left", validate="many_to_one")` avec `data/referentiel_externe.csv` (12 villes : `pays`, `continent`, `profil_touristique`), avec contrôle strict **10 000 → 10 000 lignes** et 0 valeur manquante, exporté vers `data/stay_listings_clean.csv` (**10 000 × 26**).

---

## 5. Principaux résultats et visualisations
- **Profils touristiques :** le segment *Métropole internationale* (4 123 annonces) génère le revenu annuel médian le plus élevé (**15 400 USD/an**, 96 USD/nuit, 6,0 % de tarifs premium), devant *Culture & balnéaire* (**14 400 USD/an**), *Culture & patrimoine* (**13 100 USD/an**) et *Soleil & loisirs* (**11 000 USD/an**, 0 % premium).
- **Écarts par ville :** les tarifs médians à la nuitée culminent à **New York (101 USD)**, **Londres (96 USD)** et **Paris (96 USD)**, tandis que **Bangkok (56 USD)**, **Mexico City (58 USD)** et **Cape Town (60 USD)** affichent les prix d'entrée les plus bas.
- **Tranches de prix et demande :** la part d'annonces en forte demande (`high_demand`) diminue régulièrement quand le tarif monte : **33,6 %** pour les logements ≤ 60 USD/nuit, **24,2 %** entre 61 et 100 USD, **20,3 %** entre 101 et 150 USD et **16,7 %** au-delà de 150 USD.
- **Segments prioritaires :** **1 461 annonces** cumulent forte demande et capacité ≥ 4 personnes, pour un revenu annuel médian de **21 900 USD/an** (moyenne : **24 571 USD/an**).

![Revenu annuel médian par profil touristique](figures/revenu_median_profil_touristique.png)

![Prix médian à la nuit par ville](figures/prix_median_par_ville.png)

![Évolution hebdomadaire des inscriptions d'hôtes](figures/evolution_inscriptions_hotes.png)

---

## 6. Limites et répartition du binôme

### Limites de l'analyse
- **Données synthétiques :** le jeu Kaggle simule un marché de location courte durée et ne reflète pas une plateforme réelle en production.
- **Date reconstituée :** en l'absence de date calendaire native, `date_inscription_hote` est estimée à partir de `host_years` (référence `2026-12-01`) et ne capture pas la saisonnalité fine des réservations.
- **Absence de causalité :** les croisements mettent en évidence des corrélations sans établir de lien causal direct.

### Équipe (`aboulfaidhafsa/projet-analyse`)
- **Justin (`@Justinbdna`) :** configuration environnement/Git, exploration (`01_exploration.ipynb`), nettoyage, jointure et export (`02_nettoyage.ipynb`), relecture et validation finale.
- **Hafsa (`@aboulfaidhafsa`) :** analyse métier, agrégations, analyse temporelle et visualisations (`03_analyse_visualisations.ipynb`, `figures/`), documentation initiale et source Kaggle.

# Seattle : prédire la consommation d'énergie et les émissions de CO₂ des bâtiments

La ville de Seattle vise la neutralité carbone en 2050. Mesurer la consommation d'un bâtiment coûte cher : ce projet cherche à la **prédire** à partir des relevés de 2016, pour les bâtiments **non résidentiels** jamais mesurés.

- **Deux cibles** : la consommation d'énergie, `SiteEnergyUse(kBtu)`, et les émissions, `TotalGHGEmissions` (tonnes de CO₂e).
- **Une question annexe** : l'ENERGY STAR Score aide-t-il à prédire ?

Projet réalisé pendant une formation data, à partir d'un brief de groupe. Ce dépôt contient mon parcours, de l'exploration à un premier modèle de régression linéaire.

## Résultats

| Cible | R² validation croisée | R² test | R² test sans 2 bâtiments atypiques |
|---|---|---|---|
| Énergie | 0,73 | 0,12 | 0,60 |
| Émissions | 0,47 | 0,04 | 0,26 |

- **Le modèle bat la référence** (prédire la moyenne, R² ≈ 0) en validation croisée, mais **son score chute sur le test**.
- **Deux bâtiments expliquent l'essentiel de cette chute.** *Plant 2 Site* a une consommation hors norme : 448 millions de kBtu réels, 31 millions prédits. *Park West Skilled Nursing*, une maison de soins, est classée comme un hôpital. Le score officiel reste celui du test complet ; la dernière colonne est un diagnostic.
- **L'ENERGY STAR Score n'est pas retenu** : il n'ajoute que 0,002 à 0,003 de R² en validation, et il est calculé à partir de la consommation mesurée, donc inconnu pour un bâtiment jamais mesuré.

**Limites** : le modèle linéaire donne des prédictions négatives pour certains petits bâtiments (31 sur 327 pour l'énergie, 55 pour les émissions), et les émissions dépendent du mélange gaz / électricité, absent des variables.

## Contenu du dépôt

```
Seattle/
├── AnalyseExplorateur/
│   ├── S_EDA.ipynb                    Phase 1 : exploration et décisions de nettoyage
│   └── S_EDAclaude.ipynb              Variante de comparaison
├── Transformation/
│   ├── S_Transformation.ipynb         Phase 2 : nettoyage, variables, découpage train / test
│   └── S_TransformationClaude.ipynb   Variante de comparaison
├── Modelisation/
│   └── S_Modelisation.ipynb           Phase 3 : régression linéaire et évaluation
├── Dataset/
│   ├── 2016-building-energy-benchmarking-….csv   Données brutes
│   ├── S_SeattleNettoye.csv           Données nettoyées, produites par la phase 2
│   └── variable_fr.ipynb              Contexte du brief et description des variables
├── requirements.txt
└── README.md
```

Les notebooks `…claude` ont été réalisés avec Claude, comme modèles de comparaison. Ils n'écrivent aucun fichier.

## Installation

Il faut **Python 3.15**. Le dossier `.venv` n'est pas versionné : il se recrée avec les commandes ci-dessous.

**Windows (PowerShell)**

```powershell
git clone https://github.com/Stephane1902/Seattle.git
cd Seattle
py -3.15 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
git clone https://github.com/Stephane1902/Seattle.git
cd Seattle
python3.15 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

> **Windows** : si un import échoue avec « Une stratégie de contrôle d'application a bloqué ce fichier », c'est Windows (souvent le Contrôle intelligent des applications) qui bloque une bibliothèque, et non une erreur du projet.

## Exécution

Ouvrir le dossier `Seattle` dans VS Code (extensions Python et Jupyter), choisir le noyau `.venv`, puis lancer les notebooks dans cet ordre :

1. `AnalyseExplorateur/S_EDA.ipynb`
2. `Transformation/S_Transformation.ipynb`, qui réécrit `Dataset/S_SeattleNettoye.csv`
3. `Modelisation/S_Modelisation.ipynb`, qui lit ce fichier

Le fichier nettoyé est fourni : chaque notebook peut aussi se lancer seul. Les chemins sont relatifs au dossier du notebook, et `RANDOM_STATE = 42` fixe le découpage et les plis de validation.

## Démarche

**1. Exploration.** Chaque étape se termine par une observation et une décision. Les données brutes comptent 3 376 bâtiments et 46 colonnes, dont 1 668 bâtiments non résidentiels.

**2. Transformation.** Il reste 1 631 bâtiments après retrait de 20 cibles invalides et de 17 lignes signalées `Outlier` par la ville.

- Les colonnes issues de la mesure (électricité, gaz, vapeur, intensités) sont exclues : elles contiennent déjà la réponse (**fuite de données**).
- Restent 12 variables : 9 numériques et 3 catégorielles.
- Le découpage est figé dans la colonne `jeu` : 1 304 bâtiments en train, 327 en test.
- Les valeurs manquantes sont comblées avec des médianes apprises sur le train seulement.

**3. Modélisation.** Une régression linéaire par cible, dans un `Pipeline` scikit-learn (mise à l'échelle et One-Hot). Elle est validée sur 5 plis, puis évaluée une seule fois sur le test.

## Données

*2016 Building Energy Benchmarking*, données ouvertes de la ville de Seattle.

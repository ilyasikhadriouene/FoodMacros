# Food Macros

Application web en **Python / Flask** qui permet de composer un repas (aliment + quantité en grammes), de récupérer ses valeurs nutritionnelles normalisées pour 100 g (calories, protéines, glucides, fibres, lipides) via un cache SQLite et plusieurs sources/APIs, puis de calculer automatiquement les totaux du repas.

## Fonctionnalités prévues
- Ajout d'un aliment et d'un grammage (gestion des décimales avec virgule ou point).
- Normalisation des données nutritionnelles pour 100 g (conversion `kJ` → `kcal` si nécessaire).
- Stratégie multi-source avec **cache SQLite** (`food_cache`), puis **Open Food Facts** et **USDA FoodData Central** en secours.
- Calcul automatique des macros par ingrédient et du total du repas.
- Suppression d'un ingrédient ou réinitialisation du repas courant.

## Architecture du projet

```text
Food_Macros/
├── .env.example
├── .gitignore
├── README.md
├── requirements.txt
├── run.py
└── app/
    ├── __init__.py
    ├── db.py
    ├── macros.py
    ├── routes.py
    ├── services/
    │   ├── __init__.py
    │   ├── base.py
    │   ├── openfoodfacts.py
    │   └── usda.py
    ├── static/
    │   └── style.css
    └── templates/
        ├── base.html
        └── index.html
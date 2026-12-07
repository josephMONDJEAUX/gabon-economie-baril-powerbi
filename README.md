<div align="center">

# 🇬🇦 Gabon : une économie au rythme du baril

**Analyse des exportations, de la production pétrolière et des recettes de l'État entre 2019 et 2024 avec Power BI.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-257DE0?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Source](https://img.shields.io/badge/Source-Banque%20de%20France-0D1B2A?style=for-the-badge)

</div>

![Aperçu du tableau de bord](dashboard.png)

## Présentation du projet

J'ai réalisé ce projet pour mieux comprendre la dépendance de l'économie gabonaise au pétrole et voir comment les variations du prix du baril influencent les exportations et les recettes de l'État.

En analysant les données, je me suis intéressé à une question : **pourquoi la valeur des exportations et les recettes publiques varient-elles autant alors que la production pétrolière reste relativement stable ?**

L'objectif est de mettre en évidence le poids du pétrole dans l'économie du Gabon et de mieux comprendre les conséquences de cette dépendance.

## Quelques résultats intéressants

L'analyse des données fait ressortir plusieurs éléments :

- Le pétrole représente **environ deux tiers des exportations** du Gabon entre 2020 et 2024, avec une part comprise entre 61 % et 66 %.
- Entre 2020 et 2022, la production pétrolière passe de 10,8 à 10,4 millions de tonnes. Pourtant, la valeur des exportations augmente fortement, passant de **1 675 à 4 127 milliards de FCFA**. Cette hausse s'explique principalement par l'augmentation du prix du baril, qui passe de 41 à 97 dollars.
- La dépendance des recettes de l'État au pétrole est également importante. Sa contribution passe de **36 % en 2021 à 53 % en 2022**, avant de redescendre à 40 % en 2024.

Ce qui ressort de cette analyse, c'est que les revenus du Gabon dépendent fortement de l'évolution du prix du pétrole sur le marché international. Même lorsque la production change peu, les recettes peuvent fortement augmenter ou diminuer.

Cela montre l'importance de diversifier les sources de revenus du pays pour limiter cette dépendance.

## Construction du projet

Pour réaliser ce tableau de bord, j'ai utilisé Power BI pour la visualisation et DAX pour les calculs et les indicateurs.

J'ai organisé les données autour d'un **modèle en étoile** composé de deux tables de dimensions et de quatre tables de faits :

```text
DimAnnee
   ├── FaitExportations ── DimProduit
   ├── FaitProduction
   ├── FaitPrixBaril
   └── FaitFinances
```

### Quelques mesures DAX utilisées

Calcul de la production pétrolière :

```dax
Production pétrole (Mt) =
CALCULATE (
    SUM ( FaitProduction[Quantite] ),
    DimProduit[Produit] = "Pétrole"
)
```

Part du pétrole dans les recettes de l'État :

```dax
Part pétrole recettes État =
DIVIDE (
    SUM ( FaitFinances[Recettes_petrolieres] ),
    SUM ( FaitFinances[Recettes_budgetaires] )
)
```

Indice du prix du baril (base 100 en 2021) :

```dax
Indice prix du baril =
VAR Base =
    CALCULATE (
        [Prix du baril (USD)],
        REMOVEFILTERS ( DimAnnee ),
        DimAnnee[Annee] = 2021
    )
RETURN
    DIVIDE ( [Prix du baril (USD)], Base ) * 100
```

J'ai également utilisé des indices en base 100 pour comparer l'évolution du volume, de la valeur des exportations et du prix du baril sur un même graphique, malgré leurs unités différentes.

## Fichiers du projet

| Fichier | Description |
|---|---|
| `ecogabon.pbix` | Tableau de bord Power BI |
| `gabon_powerbi_donnees.xlsx` | Fichier Excel contenant les données utilisées, organisées par onglet |
| `theme_gabon_data.json` | Thème de couleurs utilisé dans Power BI |
| `dashboard.pdf` | Export du tableau de bord au format PDF |

## Comment ouvrir le projet ?

1. Installer Power BI Desktop (gratuit).
2. Télécharger le dépôt.
3. Ouvrir le fichier `ecogabon.pbix`.

Si les visuels ne s'affichent pas correctement, il peut être nécessaire de modifier le chemin du fichier Excel dans Power BI, via *Transformer les données > Paramètres de la source de données*.

## Sources des données

Les données utilisées proviennent principalement des fiches Gabon de la Banque de France, dans les éditions 2023 et 2024, publiées dans le cadre de la coopération monétaire Afrique-France.

Les montants sont exprimés en milliards de FCFA et le prix du baril en dollars américains.

---

<div align="center">

**Joseph Mondjeaux** · Data Analyst

[LinkedIn](https://www.linkedin.com/in/joseph-mondjeaux) · wenseslasmondjeaux@gmail.com

</div>

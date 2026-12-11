# NutriPlan

> Bien manger selon son objectif, sans y passer des heures ni exploser son budget.

**NutriPlan** est une application mobile open source qui aide les étudiants et jeunes actifs ayant un objectif ou une contrainte alimentaire (perte de poids, prise de masse, allergie, sans gluten, carence) à planifier leurs repas de la semaine : un plan personnalisé, des menus avec les macros de chaque repas, une liste de courses exacte et la comparaison du panier dans les magasins proches.

Projet Fil Rouge 2027 · Groupe 6 · Master Tech-Lead / CTO · HETIC. Énoncé : <https://learn.glassworks.tech/projet-fil-rouge-2027/>

## Le problème

Les étudiants et jeunes actifs qui suivent un objectif ou une contrainte alimentaire ont du mal à planifier chaque semaine des repas adaptés à leur objectif et à leur budget, parce que les informations sont éparpillées entre applis de calories, sites de recettes et prix des magasins, qu'ils doivent recouper eux-mêmes. Cela leur coûte ≈ 2 h de planification par semaine, des courses plus chères que nécessaire, et souvent l'abandon de leur objectif.

## La solution

Un seul parcours, de l'objectif santé jusqu'au ticket de caisse :

```mermaid
flowchart LR
    A[1. Profil] --> B[2. Plan] --> C[3. Mode de cuisine] --> D[4. Recettes] --> E[5. Liste de courses] --> F[6. Panier optimisé]
```

| Fonctionnalité | Description |
|---|---|
| Plan personnalisé | Perte de poids, prise de masse, équilibré, carence, sans gluten, allergies (plans cumulables) |
| Menus de la semaine | Mode batch cooking ou cuisine du quotidien |
| Macros par repas | kcal, protéines, glucides, lipides comparés à l'objectif du jour |
| Panier le moins cher | Comparaison du prix total du panier dans les magasins à proximité |

> NutriPlan accompagne mais ne remplace pas l'avis d'un professionnel de santé.

## Organisation du dépôt

```
.
├── README.md
└── cadrage/
    └── jalon-1/          # J1 – Problème, terrain et marché
        ├── README.md
        └── pres-nutrition.pptx
```

## Jalons

| Jalon | Livrable | Dossier | Tag |
|---|---|---|---|
| J1 | Problème, terrain et marché | [cadrage/jalon-1](./cadrage/jalon-1/README.md) | `jalon-1` |

## Équipe

- Alexendre Elie
- Aboubakar Bamba
- Benjamin Leclerc

## Licence

À définir (licence approuvée OSI, justifiée au regard du modèle économique).

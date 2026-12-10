# NutriPlan

> Bien manger selon son objectif, sans y passer des heures ni exploser son budget.

**NutriPlan** est une application mobile open source qui aide les étudiants et jeunes actifs ayant un objectif ou une contrainte alimentaire (perte de poids, prise de masse, allergie, sans gluten, carence) à planifier leurs repas de la semaine : un plan personnalisé, des menus avec les macros de chaque repas, une liste de courses exacte et la comparaison du panier dans les magasins proches.

Projet Fil Rouge 2027 · Groupe 6 · Master Tech-Lead / CTO · HETIC. Énoncé : <https://learn.glassworks.tech/projet-fil-rouge-2027/>

## Le problème

Les étudiants et jeunes actifs qui suivent un objectif ou une contrainte alimentaire ont du mal à planifier chaque semaine des repas adaptés à leur objectif et à leur budget, parce que les informations sont éparpillées entre applis de calories, sites de recettes et prix des magasins, qu'ils doivent recouper eux-mêmes. Cela leur coûte ≈ X h de planification et ≈ Y € de courses en trop par semaine, et souvent l'abandon de leur objectif.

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



## Validation de la cible : questions-réponses simulées – Aboubakar Bamba

**Partie réalisée par Aboubakar Bamba.** Chaque membre du groupe ajoutera la sienne, avec des questions posées à son entourage.


### Profil 1 : Lucas, 21 ans, étudiant, prise de masse

**Quel est ton objectif alimentaire ?**<br>
« Prendre 5 kg de muscle. Je vais à la salle quatre fois par semaine, mais je stagne. »

**Comment prépares-tu tes repas et tes courses ?**<br>
« Je compte mes protéines sur une appli, je cherche des recettes sur TikTok et je fais ma liste dans mes notes. J'y passe bien deux heures le dimanche. »

**Qu'est-ce qui te bloque le plus ?**<br>
« Le prix. Le poulet et le skyr, ça monte vite. Je sais qu'il y a moins cher ailleurs, mais je ne vais pas comparer trois magasins à la main. »

**Utiliserais-tu NutriPlan ?**<br>
« Oui, si l'appli me donne les repas et le panier le moins cher. Je paierais 3 ou 4 € par mois, pas plus. »

### Profil 2 : Sarah, 26 ans, jeune active, perte de poids

**Quel est ton objectif alimentaire ?**<br>
« Perdre 8 kg. J'ai déjà essayé deux fois. »

**Comment prépares-tu tes repas et tes courses ?**<br>
« Je ne prépare pas vraiment. Je rentre à 19 h 30, je regarde ce qu'il reste et, souvent, je commande. »

**Qu'est-ce qui te bloque le plus ?**<br>
« Le temps. Mon appli me dit que j'ai trop mangé, mais jamais quoi manger. Au bout de trois semaines, j'abandonne. »

**Utiliserais-tu NutriPlan ?**<br>
« Oui, surtout avec le batch cooking. Mais si je dois peser et saisir chaque aliment, j'arrête. »

### Profil 3 : Inès, 23 ans, étudiante, maladie cœliaque

**Quelle est ta contrainte alimentaire ?**<br>
« Zéro gluten. Ce n'est pas un choix : au moindre écart, je suis malade. »

**Comment prépares-tu tes repas et tes courses ?**<br>
« Je lis toutes les étiquettes et je refais toujours les cinq mêmes plats, parce que je sais qu'ils sont sûrs. »

**Qu'est-ce qui te bloque le plus ?**<br>
« Le prix des produits sans gluten, et la peur de me tromper. »

**Utiliserais-tu NutriPlan ?**<br>
« Seulement si je peux vérifier d'où viennent les infos sur les allergènes. Une seule erreur et je désinstalle. »

### Profil 4 (hors cible) : ma sœur, sans objectif alimentaire

**Moi : As-tu un objectif ou une contrainte alimentaire ?**<br>
**Ma sœur :** « Non, je mange un peu de tout, je ne me prends pas la tête. »

**Moi : Comment prépares-tu tes repas et tes courses ?**<br>
**Ma sœur :** « Je fais mes courses une fois par semaine et je prends à peu près toujours la même chose. »

**Moi : Qu'est-ce qui te bloque le plus ?**<br>
**Ma sœur :** « Pas grand-chose, à part trouver des idées de temps en temps. »

**Moi : Utiliserais-tu NutriPlan ?**<br>
**Ma sœur :** « Pour les idées de recettes, peut-être. Mais je ne paierais pas : je n'ai pas vraiment de problème à régler. »


**Hypothèse retenue :** ce qui définit notre cible est d'abord **l'objectif ou la contrainte alimentaire**. Les étudiants et jeunes actifs sont les plus concernés, car ils manquent à la fois de temps et de budget.



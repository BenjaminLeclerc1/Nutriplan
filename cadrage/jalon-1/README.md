# Jalon 1 – Problème, terrain et marché

NutriPlan · Groupe 6 · Alexendre Elie, Aboubakar Bamba, Benjamin Leclerc

Support de présentation : [pres-nutrition.pptx](./pres-nutrition.pptx)

## 1. Énoncé en deux phrases

**Problème.** Les étudiants et jeunes actifs qui suivent un objectif ou une contrainte alimentaire (perte de poids, prise de masse, allergie, sans gluten, carence) ont du mal à planifier chaque semaine des repas adaptés à leur objectif et à leur budget, parce que les informations sont éparpillées entre applis de calories, sites de recettes et prix des magasins, qu'ils doivent recouper eux-mêmes, ce qui leur coûte ≈ 2 h de planification par semaine, des courses plus chères que nécessaire, et souvent l'abandon de leur objectif.

**Solution.** NutriPlan est une application mobile qui permet aux étudiants et jeunes actifs ayant un objectif ou une contrainte alimentaire de manger adapté sans y passer des heures ni dépasser leur budget, grâce à un plan personnalisé, des menus de la semaine avec les macros de chaque repas et la comparaison du panier dans les magasins proches.

> ≈ 2 h : estimation issue d'un seul entretien (Lucas), à confirmer. Le surcoût des courses n'a pas encore été mesuré.

### Le constat chiffré

| Chiffre | Constat | Source |
|---|---|---|
| ≈ 1 adulte / 2 | est en surpoids ou obèse en France | Obépi-Roche 2020 |
| ≈ +20 % | de hausse des prix alimentaires entre 2021 et 2023 | INSEE |
| ≈ 30 kg | de déchets alimentaires par habitant et par an | ADEME |
| ≈ 1 % | de la population atteinte de maladie cœliaque | AFDIAG |

### Les douleurs

| Douleur | Manifestation |
|---|---|
| Temps | Chercher des recettes, calculer quantités et macros, faire la liste, comparer les magasins, chaque semaine |
| Argent | Prix différents d'un magasin à l'autre, achats impulsifs, produits jetés, produits « sans gluten » plus chers |
| Santé | Allergène oublié, carence qui persiste, apports mal calculés pour l'objectif |
| Manque de connaissances | Ne sait pas estimer ses besoins, ignore les macros de ses repas, ne sait pas quoi manger pour sa carence |

## 2. Preuves terrain

Nous avons mené **4 entretiens** : trois personnes de notre cible et une hors cible, pour comparer. Compte rendu complet : [questions-réponses](./questions-reponses-validation-cible.md).

| Personne | Fonction | Organisation | Profil |
|---|---|---|---|
| Lucas Mendez, 21 ans | Étudiant | Université Paris Cité | Prise de masse |
| Sarah Chafoui, 26 ans | Jeune active, employée de caisse | Naturalia | Perte de poids |
| Inès Lanane, 23 ans | Étudiante | Université Paris Cité | Maladie cœliaque |
| Namizata Bamba | Étudiante | Université Paris Dauphine | Hors cible |

**Ce que nous avons appris.** Les trois personnes ayant un objectif ou une contrainte alimentaire utiliseraient NutriPlan, chacune à une condition : un prix bas pour Lucas (3 à 4 € par mois maximum), aucune saisie aliment par aliment pour Sarah, des informations vérifiables sur les allergènes pour Inès. Lucas passe environ deux heures par semaine à s'organiser.

**Ce qui contredit nos hypothèses.** Le budget n'est pas le premier blocage de tous : pour Sarah, c'est le temps, et pour Inès, la peur de se tromper compte autant que le prix. Suivre ses macros ne suffit pas non plus : l'appli de Sarah lui dit qu'elle a trop mangé, mais jamais quoi manger. Enfin, c'est l'objectif ou la contrainte alimentaire qui crée le besoin : sans objectif ni contrainte, la personne hors cible ne paierait pas.

## 3. Carte des parties prenantes

```mermaid
flowchart LR
    U["Étudiant·e / jeune actif et son foyer<br/>subit · décide · paie"]
    N["NutriPlan (nous)"]
    M["Magasins & enseignes<br/>fixent les prix"]
    S["Médecin, diététicien·ne<br/>influence"]
    C["Coachs & réseaux sociaux<br/>influence"]
    P["Mutuelles / employeurs<br/>paie – piste à valider"]

    S -. conseillent .-> U
    C -. influencent les choix .-> U
    U == "courses de la semaine" ==> M
    U == abonnement premium ==> N
    M == promos sponsorisées ==> N
    P == prévention ==> N
    N -- "plan · menus · panier" --> U
```

Légende : `==>` flux d'argent · `-.->` influence · `-->` valeur rendue.
**Douleur principale** de l'utilisateur : ≈ 2 h / semaine à planifier, budget qui dérape, risque santé.

## 4. Paysage concurrentiel

### Matrice de positionnement

Chaque axe est une échelle de 0 à 3. Chaque niveau correspond à ce que l'outil fait concrètement, ce qui se vérifie en l'utilisant.

| Niveau | Besoins nutritionnels (axe vertical) : ce que l'outil fait de mon objectif et de mes contraintes | Prix des courses (axe horizontal) : ce que l'outil fait du prix de mon panier |
|---|---|---|
| 0 | **Ignore** : aucune donnée nutritionnelle | **Ignore** : aucun prix |
| 1 | **Filtre** : exclut selon un régime ou des allergènes | **Estime** : prix approximatif, calculé à la main |
| 2 | **Mesure** : affiche kcal et macros, mais ne dit pas quoi manger | **Prix réel** d'un seul magasin |
| 3 | **Prescrit** : menus calculés à partir du profil (besoins, objectif, contraintes) | **Compare** le même panier dans plusieurs magasins proches |

```mermaid
quadrantChart
    title Positionnement des alternatives (niveaux 0 à 3)
    x-axis Prix ignoré --> Prix comparé entre magasins
    y-axis Nutrition ignorée --> Nutrition prescrite
    quadrant-1 Nutrition + budget
    quadrant-2 Nutrition seule
    quadrant-3 Ni l'un ni l'autre
    quadrant-4 Budget seul
    Diététicien·ne: [0.125, 0.875]
    MyFitnessPal: [0.125, 0.625]
    Mealie open source: [0.125, 0.375]
    Notes, Excel et prospectus: [0.375, 0.125]
    Jow: [0.625, 0.375]
    Quiestlemoinscher: [0.875, 0.125]
    NutriPlan: [0.875, 0.875]
```

**Pourquoi ces deux axes ?** Ce sont les deux moitiés de notre problème : la santé (manger selon son objectif et ses contraintes) et l'argent (payer ses courses le moins cher possible). Les alternatives atteignent le niveau 3 sur un seul axe, jamais sur les deux.

### Tableau comparatif

| Alternative | Type | Nutrition (0-3) | Prix (0-3) | Limite principale |
|---|---|---|---|---|
| Statu quo : notes / Excel + prospectus | À la main | 0 · Ignore | 1 · Estime | Long, à refaire chaque semaine |
| Diététicien·ne | Service humain | 3 · Prescrit | 0 · Ignore | Coûteux, pas de suivi quotidien ni de courses |
| MyFitnessPal | Appli de suivi | 2 · Mesure | 0 · Ignore | Compte, mais ne dit pas quoi manger |
| Mealie | Open source (auto-hébergé) | 1 · Filtre | 0 · Ignore | Gestionnaire de recettes, pas de plan nutritionnel |
| Jow | Appli de menus + courses | 1 · Filtre | 2 · Prix réel (1 magasin) | Peu adapté aux contraintes médicales et objectifs précis |
| Quiestlemoinscher | Comparateur de prix | 0 · Ignore | 3 · Compare | Aucun lien avec la nutrition |
| **NutriPlan** | Appli open source | **3 · Prescrit** | **3 · Compare** | |

### Conclusion : créer ou contribuer ?

Les solutions existantes sont fortes sur un axe, jamais sur les deux.
Aucune ne relie objectif nutritionnel, contraintes alimentaires et prix réel du panier.
Nous créons donc un **nouveau projet open source**, en nous inspirant des briques existantes (ex. Mealie pour la gestion des recettes).

## Déclaration d'usage de l'IA

Nous avons utilisé Claude Code (modèle Claude Opus) pour convertir notre présentation en README Markdown, générer les schémas Mermaid (parcours, parties prenantes, matrice) et proposer une première version du tableau comparatif. Claude Code a aussi aidé à rédiger la synthèse des preuves terrain et la fiche individuelle d'Aboubakar Bamba.
Le problème, la solution, les cibles et les choix de positionnement viennent du groupe ; l'IA n'a interrogé aucun utilisateur.
Nous avons relu et validé l'ensemble du contenu, dont nous restons responsables.

## Contribution et regard critique

- [Alexendre Elie](./elie-alexendre-contribution-critique.md)
- [Aboubakar Bamba](./bamba-aboubakar-contribution-critique.md)
- [Benjamin Leclerc](./leclerc-benjamin-contribution-critique.md)

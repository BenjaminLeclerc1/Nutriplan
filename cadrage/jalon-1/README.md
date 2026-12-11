# Jalon 1 – Problème, terrain et marché

NutriPlan · Groupe 6 · Alexendre Elie, Aboubakar Bamba, Benjamin Leclerc

Support de présentation : [pres-nutrition.pptx](./pres-nutrition.pptx)

## 1. Énoncé en deux phrases

**Problème.** Les étudiants et jeunes actifs qui suivent un objectif ou une contrainte alimentaire (perte de poids, prise de masse, allergie, sans gluten, carence) ont du mal à planifier chaque semaine des repas adaptés à leur objectif et à leur budget, parce que les informations sont éparpillées entre applis de calories, sites de recettes et prix des magasins, qu'ils doivent recouper eux-mêmes, ce qui leur coûte ≈ X h de planification et ≈ Y € de courses en trop par semaine, et souvent l'abandon de leur objectif.

**Solution.** NutriPlan est une application mobile qui permet aux étudiants et jeunes actifs ayant un objectif ou une contrainte alimentaire de manger adapté sans y passer des heures ni dépasser leur budget, grâce à un plan personnalisé, des menus de la semaine avec les macros de chaque repas et la comparaison du panier dans les magasins proches.

> X et Y : moyennes issues de notre questionnaire (à compléter).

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
| Stress | « Qu'est-ce qu'on mange ce soir ? », culpabilité, objectif abandonné |

## 2. Preuves terrain

> À compléter avec les résultats réels.

- **Questionnaire** : [lien vers le questionnaire]() · [lien vers les résultats]() · N réponses
- **Entretiens** : N entretiens

| Personne | Rôle / organisation | Profil cible |
|---|---|---|
| … | … | Étudiant·e, prise de masse |
| … | … | Jeune actif·ve, perte de poids |
| … | … | Personne cœliaque |
| … | … | Parent d'enfant allergique |

**Ce que nous avons appris** (dont ce qui contredit nos hypothèses initiales) :

- …

### Synthèse des questions-réponses – Aboubakar Bamba

Quatre profils interrogés : trois dans notre cible et un hors cible. Réponses complètes : [questions-reponses-validation-cible.md](./questions-reponses-validation-cible.md).

| Profil | Objectif ou contrainte | Blocage principal | Utiliserait NutriPlan ? |
|---|---|---|---|
| Lucas, 21 ans, étudiant | Prise de masse | Le prix, trop long à comparer entre magasins | Oui, pour les repas et le panier le moins cher (3 à 4 € par mois maximum) |
| Sarah, 26 ans, jeune active | Perte de poids | Le temps, et une appli qui ne dit pas quoi manger | Oui, surtout pour le batch cooking, mais sans saisir chaque aliment |
| Inès, 23 ans, étudiante | Maladie cœliaque | Le prix du sans gluten et la peur de se tromper | Seulement si la source des infos sur les allergènes est vérifiable |
| Ma sœur (hors cible) | Aucun | Pas grand-chose, parfois le manque d'idées | Peut-être pour les recettes, mais sans payer |

**Ce qu'on en retient :**

- **Le besoin vient de l'objectif ou de la contrainte alimentaire** : les trois profils qui en ont un utiliseraient NutriPlan, celui qui n'en a pas ne voit pas de problème à régler.
- **Le prix et le temps sont les principaux blocages** : le prix revient chez Lucas et Inès, le temps chez Sarah, et Lucas passe environ deux heures par semaine à s'organiser.
- **Chacun pose sa condition** : un prix bas, une utilisation sans saisie, des informations fiables sur les allergènes.

**Hypothèse retenue :** notre cible se définit d'abord par **l'objectif ou la contrainte alimentaire**. Les étudiants et jeunes actifs sont les plus concernés, car ils manquent de temps et de budget. Quatre réponses ne suffisent pas à la valider : le questionnaire devra la confirmer.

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
    U == "courses ≈ Y € / sem." ==> M
    U == abonnement premium ==> N
    M == promos sponsorisées ==> N
    P == prévention ==> N
    N -- "plan · menus · panier" --> U
```

Légende : `==>` flux d'argent · `-.->` influence · `-->` valeur rendue.
**Douleur principale** de l'utilisateur : ≈ X h / semaine à planifier, budget qui dérape, risque santé.

## 4. Paysage concurrentiel

### Matrice de positionnement

```mermaid
quadrantChart
    title Positionnement des alternatives
    x-axis Budget non pris en compte --> Prix réel du panier
    y-axis Nutrition générique --> Nutrition personnalisée
    quadrant-1 Nutrition + budget
    quadrant-2 Nutrition seule
    quadrant-3 Ni l'un ni l'autre
    quadrant-4 Budget seul
    Diététicien·ne: [0.18, 0.94]
    MyFitnessPal: [0.16, 0.72]
    Mealie open source: [0.22, 0.41]
    Notes, Excel et prospectus: [0.33, 0.16]
    Jow: [0.62, 0.43]
    Quiestlemoinscher: [0.82, 0.10]
    NutriPlan: [0.85, 0.92]
```

**Pourquoi ces deux axes ?**

- **Personnalisation nutritionnelle** : objectif, allergies, carences, macros, c'est le côté « santé » du problème.
- **Prise en compte du budget** : prix réels du panier dans les magasins proches, c'est le côté « argent » du problème.

### Tableau comparatif

| Alternative | Type | Personnalisation nutritionnelle | Prix du panier | Limite principale |
|---|---|---|---|---|
| Statu quo : notes / Excel + prospectus | À la main | Faible | Partielle, manuelle | Long, à refaire chaque semaine |
| Diététicien·ne | Service humain | Très forte | Non | Coûteux, pas de suivi quotidien ni de courses |
| MyFitnessPal | Appli de suivi | Forte (calories, macros) | Non | Compte, mais ne dit pas quoi manger |
| Mealie | Open source (auto-hébergé) | Faible | Non | Gestionnaire de recettes, pas de plan nutritionnel |
| Jow | Appli de menus + courses | Moyenne | Partielle | Peu adapté aux contraintes médicales et objectifs précis |
| Quiestlemoinscher | Comparateur de prix | Aucune | Forte | Aucun lien avec la nutrition |

### Conclusion : créer ou contribuer ?

Les solutions existantes sont fortes sur un axe, jamais sur les deux.
Aucune ne relie objectif nutritionnel, contraintes alimentaires et prix réel du panier.
Nous créons donc un **nouveau projet open source**, en nous inspirant des briques existantes (ex. Mealie pour la gestion des recettes).

## Déclaration d'usage de l'IA

Nous avons utilisé Claude Code (modèle Claude Opus) pour convertir notre présentation en README Markdown, générer les schémas Mermaid (parcours, parties prenantes, matrice) et proposer une première version du tableau comparatif.
Le problème, la solution, les cibles et les choix de positionnement viennent du groupe ; l'IA n'a interrogé aucun utilisateur.
Nous avons relu et validé l'ensemble du contenu, dont nous restons responsables.

## Contribution et regard critique

- [Alexendre Elie](./elie-alexendre-contribution-critique.md)
- [Aboubakar Bamba](./bamba-aboubakar-contribution-critique.md)
- [Benjamin Leclerc](./leclerc-benjamin-contribution-critique.md)

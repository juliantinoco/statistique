# Chapitre 12 - Méthodes non paramétriques
## Banque de révision (version adaptée pour l'étude)

> Cette banque de questions est une adaptation pédagogique destinée à la révision des méthodes non paramétriques en statistiques vétérinaires.

---

# Exercice 12.1 - Choix d'un test non paramétrique

## Question

Indiquez si les affirmations suivantes sont vraies ou fausses.

a) Les tests non paramétriques sont souvent appropriés lorsque les données sont ordinales.

b) Les tests non paramétriques deviennent toujours préférables lorsque la taille de l'échantillon augmente.

c) Les tests non paramétriques sont généralement plus puissants que leurs équivalents paramétriques lorsque toutes les hypothèses paramétriques sont satisfaites.

d) Les tests non paramétriques sont utiles lorsqu'il est difficile d'établir la distribution des données.

e) Les tests non paramétriques mettent davantage l'accent sur l'estimation des paramètres que sur les rangs.

## Réponse

a) Vrai

b) Faux

c) Faux

d) Vrai

e) Faux

## Points clés

- Peu d'hypothèses sur la distribution.
- Utiles avec les données ordinales.
- Souvent moins puissants que les tests paramétriques lorsque les hypothèses paramétriques sont satisfaites.

---

# Exercice 12.2 - Corrélation de Spearman

## Question

Indiquez si les affirmations suivantes sont vraies ou fausses.

a) Le coefficient de Spearman varie entre -1 et +1.

b) Il mesure l'intensité de l'association entre deux variables.

c) Il mesure nécessairement une relation linéaire.

d) Il peut être utilisé lorsque les données sont transformées en rangs.

e) Il constitue souvent une alternative à Pearson lorsque les hypothèses paramétriques sont douteuses.

## Réponse

a) Vrai

b) Vrai

c) Faux

d) Vrai

e) Vrai

## Points clés

- Basé sur les rangs.
- Détecte les relations monotones.
- Moins sensible aux valeurs extrêmes.

---

# Exercice 12.3 - Choix du test approprié

## Question

Des lapins sont répartis aléatoirement dans deux groupes : traitement et témoin.

La concentration d'insuline est mesurée avant et après traitement.

Indiquez quelles affirmations sont justifiées.

a) Un test apparié est toujours nécessaire.

b) Les différences doivent être analysées dans chaque groupe.

c) Les observations sont indépendantes entre groupes.

d) Un test t à deux échantillons est automatiquement approprié.

e) Une petite taille d'échantillon peut rendre les méthodes non paramétriques préférables.

## Réponse

a) Faux

b) Vrai

c) Vrai

d) Faux

e) Vrai

## Points clés

- Toujours tenir compte du plan expérimental.
- Vérifier normalité et homogénéité des variances.
- Les petits effectifs favorisent souvent une approche non paramétrique.

---

# Exercice 12.4 - Corrélation de Spearman

## Question

Deux méthodes différentes évaluent l'intensité d'un signal biologique.

a) Pourquoi tracer un nuage de points est-il utile ?

b) Pourquoi le coefficient de Spearman peut-il être préféré à Pearson ?

c) Comment interpréter une corrélation élevée ?

## Réponse

a) Le graphique permet d'examiner visuellement la relation entre les variables.

b) Une des variables est ordinale et les hypothèses de Pearson ne sont pas garanties.

c) Une valeur élevée indique une forte association monotone entre les deux mesures.

## Points clés

- Spearman travaille sur les rangs.
- La corrélation n'implique pas la causalité.
- Une relation monotone forte produit un coefficient proche de ±1.

---

# Exercice 12.5 - Test de Wilcoxon rank-sum

## Question

Un éleveur compare la taille des portées chez des chiennes provenant de grandes portées et de petites portées.

a) Quel test non paramétrique convient à cette comparaison ?

b) Quelle est l'hypothèse nulle ?

c) Comment interpréter un résultat significatif ?

## Réponse

a) Le test de Wilcoxon rank-sum (Mann-Whitney).

b) Les deux populations possèdent la même médiane ou la même distribution.

c) Il existe une différence entre les deux groupes.

## Points clés

- Comparaison de deux groupes indépendants.
- Alternative non paramétrique au test t indépendant.

---

# Exercice 12.6 - Test de Wilcoxon signed-rank

## Question

Le poids de chiens est mesuré avant et après un régime amaigrissant.

a) Quel test convient à cette situation ?

b) Quelle est l'hypothèse nulle ?

c) Quelle conclusion peut être tirée si le résultat est significatif ?

## Réponse

a) Test des rangs signés de Wilcoxon.

b) La médiane des différences est nulle.

c) Le régime a probablement modifié le poids des chiens.

## Points clés

- Données appariées.
- Alternative non paramétrique au test t apparié.

---

# Exercice 12.7 - Comparaison de deux régimes

## Question

Deux groupes de chiens suivent des régimes différents.

Le premier groupe reçoit un nouveau régime.

Le second groupe reçoit un régime standard.

a) Quel test utiliser pour comparer les pertes de poids ?

b) Quelle est l'hypothèse nulle ?

c) Pourquoi un groupe témoin est-il important ?

## Réponse

a) Test de Wilcoxon rank-sum.

b) Les distributions des pertes de poids sont identiques.

c) Il permet de distinguer l'effet du régime de l'évolution naturelle ou des facteurs externes.

## Points clés

- Importance du groupe contrôle.
- Ne pas confondre association et causalité.

---

# Exercice 12.8 - ANOVA de Friedman

## Question

Six chiens sont exposés à trois traitements différents.

L'activité enzymatique est mesurée après chaque traitement.

a) Quel test non paramétrique est approprié ?

b) Quelle est l'hypothèse nulle ?

c) Comment identifier les groupes qui diffèrent après un résultat global significatif ?

## Réponse

a) ANOVA de Friedman.

b) Les trois traitements ont la même distribution ou la même médiane.

c) Réaliser des comparaisons post hoc avec le test de Wilcoxon signé, accompagné d'une correction de Bonferroni.

## Points clés

- Mesures répétées.
- Plus de deux conditions.
- Alternative non paramétrique à l'ANOVA à mesures répétées.

---

# Exercice 12.9 - Interprétation des tests non paramétriques

## Question

Une étude compare des niveaux biologiques entre un groupe ischémique et un groupe témoin.

a) Pourquoi les tests non paramétriques peuvent-ils être préférables ?

b) Quel test utiliser pour comparer deux groupes indépendants ?

c) Quel test utiliser pour comparer des mesures répétées chez les mêmes animaux ?

## Réponse

a) En raison de petits effectifs ou du non-respect des hypothèses paramétriques.

b) Test de Wilcoxon rank-sum.

c) Test de Wilcoxon signed-rank.

## Points clés

- Données non normales.
- Petits échantillons.
- Variables ordinales ou distributions asymétriques.

---

# Résumé des méthodes

| Situation | Test recommandé |
|-----------|----------------|
| Deux groupes indépendants | Wilcoxon rank-sum (Mann-Whitney) |
| Données appariées | Wilcoxon signed-rank |
| Plus de deux traitements avec mesures répétées | Friedman |
| Association monotone entre variables | Spearman |
| Comparaison paramétrique de deux groupes indépendants (si hypothèses respectées) | Test t indépendant |
| Comparaison paramétrique appariée | Test t apparié |

# Concepts essentiels à maîtriser

- Données ordinales
- Rangs
- Médiane
- Hypothèse nulle
- Valeur P
- Corrélation de Spearman
- Wilcoxon rank-sum
- Wilcoxon signed-rank
- Friedman ANOVA
- Comparaisons post hoc
- Correction de Bonferroni
- Association versus causalité
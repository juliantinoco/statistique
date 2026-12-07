# PTM6601 – Travail de session 2
## Visualisation et description bivariée

# Informations générales

Étudiant : Julian Tinoco
Cours : PTM6601 – Statistiques appliquées vétérinaires

Note obtenue : 19.75 / 20

Professeur :
Juan Carlos Arango Sabogal

---

# Objectif du travail

L'objectif du travail était de :

1. Produire une représentation graphique adaptée pour chaque variable.
2. Décrire la distribution de chaque variable.
3. Identifier les valeurs aberrantes potentielles.
4. Réaliser une analyse bivariée descriptive.
5. Interpréter les tendances observées.
6. Documenter l'analyse avec un script reproductible.

---

# Question 1

## Ce qui était demandé

Pour chaque variable :

- Produire une figure appropriée.
- Décrire la distribution.
- Commenter la forme.
- Identifier les valeurs aberrantes potentielles.
- Ajouter un titre et des axes adéquats.

---

## Ce que Julian a fait

### Mercure

Action :

- Transformation logarithmique.
- Histogramme.

Interprétation :

- Distribution fortement asymétrique à droite.
- Transformation utilisée pour améliorer la visualisation.

---

### Commentaire du professeur

Points positifs :

- Choix graphique approprié.

Points à améliorer :

- Décrire la forme après transformation.
- Discuter explicitement des valeurs aberrantes.

Le professeur attend :

- Symétrie ou asymétrie.
- Nombre de modes.
- Présence d'observations extrêmes.

---

### Âge

Action :

- Histogramme.
- Description générale.

Observation de Julian :

- Majorité des poissons ≤ 15 ans.
- Forte concentration entre 1 et 10 ans.

Commentaire du professeur :

Questions posées :

- La distribution est-elle unimodale ?
- Est-elle asymétrique ?
- Observe-t-on plusieurs pics ?
- Existe-t-il des valeurs extrêmes ?

Le professeur veut une description statistique plus approfondie.

---

### Sexe

Action :

Présentation correcte des effectifs.

Commentaire :

Aucune correction importante.

---

### Réservoir

Action :

Présentation correcte.

Commentaire :

Aucune correction importante.

---

### Année

Action :

Description du nombre d'échantillons par année.

Commentaire :

Accepté.

---

### Longueur

Action :

Julian affirme avoir effectué une transformation logarithmique.

Erreur identifiée :

Le graphique affiché demeure sur l'échelle originale.

Commentaire du professeur :

La figure ne correspond pas à la description.

Le texte et la figure doivent être cohérents.

---

### Variables oubliées

Variables non présentées :

- Masse
- Espèce
- Période (avant/après barrage)

Commentaire du professeur :

Ces variables étaient nécessaires pour répondre aux objectifs.

---

# Question 2

## Objectif principal

Comparer :

Période avant barrage vs après barrage

sur :

Mercure

---

## Ce que Julian a fait

Calcul :

Avant barrage :

- Moyenne = 0,37 ppm
- Médiane = 0,23 ppm

Après barrage :

- Moyenne = 1,36 ppm
- Médiane = 0,78 ppm

Conclusion :

Augmentation de la concentration de mercure après la construction.

---

## Commentaire du professeur

Points positifs :

- Très bonne interprétation.
- Bonne utilisation des mesures de tendance centrale.
- Bonne utilisation des mesures de dispersion.

Amélioration :

Présenter également :

- n avant barrage
- n après barrage

Les effectifs sont importants pour interpréter les résultats.

---

# Objectif âge → mercure

## Ce que Julian a observé

- Relation non linéaire.
- Concentrations élevées entre 7 et 10 ans.
- Faibles fréquences après 25 ans.

---

## Commentaire du professeur

Observation jugée pertinente.

Aucune correction majeure.

---

# Objectif espèce → mercure

## Ce que Julian a fait

Comparaison des moyennes.

Conclusion :

ESLU et STVI :

- concentrations plus élevées

CACA et COCL :

- concentrations plus faibles

---

## Commentaire du professeur

Problème :

Les distributions sont asymétriques.

Le professeur demande :

- Pourquoi utiliser la moyenne ?
- Pourquoi pas la médiane ?

Il faut également :

- Ajouter des mesures de dispersion.
- Décrire la variabilité.

---

# Question 3

## Script

Julian a utilisé Python.

---

## Commentaire du professeur

Points positifs :

- Script bien réalisé.
- Documentation adéquate.

Amélioration :

Masses nulles :

- la gestion doit être expliquée.
- la décision doit être justifiée.

---

# Leçons apprises

1. Décrire la forme complète des distributions.
2. Toujours discuter des valeurs aberrantes.
3. Vérifier la cohérence figure/texte.
4. Toujours inclure toutes les variables demandées.
5. Justifier moyenne vs médiane.
6. Présenter les effectifs.
7. Expliquer toute transformation ou exclusion de données.
# PTM6601 – Travail de session 3
## Estimation et tests à un échantillon

# Informations générales

Étudiant : Julian Tinoco

Note obtenue :
17.75 / 25

Professeur :
Juan Carlos Arango Sabogal

---

# Objectif pédagogique

Apprendre à :

- Estimer un paramètre.
- Construire un intervalle de confiance.
- Réaliser un test d'hypothèse.
- Vérifier les conditions d'application.
- Interpréter les résultats.

---

# Question 1

## Problématique

Déterminer si l'âge moyen des vaches à terre diffère de 5 ans.

---

## Ce que Julian a fait

Statistiques descriptives :

- n = 927
- moyenne = 5,567
- ET = 2,214
- IC95% = [5,42 ; 5,71]

Test utilisé :

- test t à un échantillon

Statistique :

- t = 7,793

Décision :

- rejet de H0

---

## Ce qui était bien

- Bon choix du test.
- Résultats numériques corrects.
- Graphique approprié.
- Statistiques descriptives pertinentes.

---

## Commentaires du professeur

### Description

Ajouter :

- description de la distribution.
- forme.
- valeurs extrêmes éventuelles.

---

### IC

Présenter ensemble :

- moyenne estimée
- intervalle de confiance

---

### Hypothèses

Erreur :

Les hypothèses sont formulées sur l'échantillon.

Correction :

Elles doivent concerner la population.

Exemple :

H0 : μ = 5

et non

H0 : la moyenne observée est 5.

---

### Conditions du test

Erreur :

Utilisation de l'unicité des identifiants pour justifier l'indépendance.

Correction :

L'indépendance découle du devis d'étude.

Le professeur attend également :

- discussion du TCL
- normalité
- justification de l'échantillon large

---

### Interprétation

Informations manquantes :

- valeur P
- interprétation de la valeur P
- interprétation de l'IC
- conclusion scientifique

---

### Présentation

Le script ne doit pas remplacer les résultats.

Les résultats doivent apparaître dans le document.

---

# Question 2

## Problématique

Déterminer si la proportion de survivantes diffère de 37%.

---

## Ce que Julian a fait

Nombre survivantes :

509

Proportion :

54,91 %

IC95 :

51,69 % à 58,11 %

Test :

Test de proportion à un échantillon

Chi carré :

126,773

Décision :

Rejet de H0

---

## Ce qui était bien

- Excellente description des données.
- Choix approprié du test.

---

## Commentaires du professeur

### IC

Incohérence possible entre :

- document
- script Python

Toujours vérifier les calculs.

---

### Hypothèses

Même erreur :

Les hypothèses doivent porter sur la population.

---

### Conditions

Conditions manquantes :

- effectifs attendus sous H0
- justification de l'approximation normale

---

### Interprétation

Manque :

- valeur P
- interprétation de P
- interprétation IC
- conclusion scientifique détaillée
- direction de l'effet

Le professeur veut savoir :

La survie est-elle plus élevée ou plus faible que 37 % ?

---

# Question 3

## Script

Python utilisé.

---

## Commentaire du professeur

Très positif :

- bien structuré
- bien commenté
- reproductible

Amélioration :

Toutes les statistiques calculées doivent être rapportées dans le document.

Exemple :

Valeurs P présentes dans le script mais absentes dans le rapport.

---

# Profil d'évaluation du professeur

Le professeur accorde énormément d'importance à :

1. L'interprétation.
2. Les conditions d'application.
3. Les hypothèses bien formulées.
4. Les conclusions scientifiques.
5. La cohérence entre code et rapport.

Le professeur pénalise fréquemment :

- résultats sans interprétation ;
- hypothèses portant sur l'échantillon ;
- absence de valeur P ;
- absence d'interprétation IC ;
- conditions incomplètes ;
- incohérences entre script et document.
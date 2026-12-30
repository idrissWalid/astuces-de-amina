---
titre: La loi d’Ohm pour un conducteur ohmique
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 9
ordre: 1
---

## Objectifs

- Définir la résistance et la conductance.
- Énoncer et utiliser la loi d'Ohm.
- Déterminer la valeur d'une résistance, dont par le code des couleurs.

## Cours

### Au départ

Dans un vieux chargeur de téléphone ou un poste radio hors d'usage, on trouve de petits cylindres à bandes colorées : ce sont des conducteurs ohmiques que l'on peut récupérer.

### La loi d'Ohm

Pour un conducteur ohmique, la tension à ses bornes est proportionnelle à l'intensité :

$$U = R \cdot I \qquad I = G \cdot U$$

- $R$ : **résistance**, en ohms (Ω) ;
- $G = \dfrac{1}{R}$ : **conductance**, en siemens (S).

Sa caractéristique est une droite passant par l'origine, de pente $G$ (pour $I = f(U)$).

### Déterminer une résistance

- à l'**ohmmètre**, composant seul, hors circuit ;
- par le rapport $R = U/I$ à partir d'une mesure ;
- avec la pente de la caractéristique ;
- avec le **code des couleurs**.

### Le code des couleurs

Noir 0, marron 1, rouge 2, orange 3, jaune 4, vert 5, bleu 6, violet 7, gris 8, blanc 9 (« Ne Manger Rien Ou Jeuner, Voilà Bien Votre Grand Bienfait »).

- 1re et 2e bague : deux chiffres ;
- 3e bague : multiplicateur (puissance de 10) ;
- 4e bague : tolérance (or : 5 %, argent : 10 %).

Marron – noir – rouge – or : $10 \times 10^2 = 1000\ \Omega$, à 5 % près.

## L'astuce d'Amina

Lis le code en partant de la bague la plus proche d'une extrémité, et l'or ou l'argent est à la fin.

Pour mesurer $R$ à l'ohmmètre, déconnecte le composant du circuit.

## À retenir

- $U = RI$ ; $I = GU$ ; $G = 1/R$.
- Unités : Ω et S.
- Code des couleurs : chiffre, chiffre, puissance de 10, tolérance.

## Exercices

### QCM

L'unité de conductance est :

- [ ] l'ohm
- [x] le siemens
- [ ] le volt

> Explication : $G = 1/R$.

### Vrai ou faux

La caractéristique $U = f(I)$ d'un conducteur ohmique est une droite passant par l'origine.

Réponse : vrai

> Explication : c'est la loi d'Ohm.

### Calcul

Une résistance a pour bagues jaune, violet, orange, or. Calcule sa valeur.

Réponse : 47 kΩ
Marge : 2 %

> Explication : jaune 4, violet 7, orange $10^3$ : $47 \times 10^3 = 47$ kΩ à 5 % près.

### Problème

Un conducteur ohmique a pour bagues rouge, rouge, marron, or. On applique 4,4 V. Calcule sa résistance, l'intensité, la conductance et la puissance reçue.

#### Étape 1

$R = 22 \times 10 = 220\ \Omega$.

#### Étape 2

$I = \dfrac{U}{R} = \dfrac{4{,}4}{220} = 0{,}020$ A $= 20$ mA ; $G = \dfrac{1}{220} \approx 4{,}5$ mS.

#### Étape 3

$P = UI = 4{,}4 \times 0{,}020 = 0{,}088$ W.

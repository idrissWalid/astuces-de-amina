---
titre: Un générateur linéaire : la pile
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 10
ordre: 2
---

## Objectifs

- Déterminer la f.é.m. et la résistance interne d'une association de générateurs en série et en concordance.
- Citer l'intérêt de l'association en parallèle.

## Cours

### Au départ

Une lampe de poche reçoit souvent trois piles les unes derrière les autres. Une radio portable en demande quatre. On les associe pour obtenir la tension nécessaire.

### En série et en concordance

Les générateurs sont montés l'un derrière l'autre, et la borne $+$ de l'un est reliée à la borne $-$ du suivant :

$$E_{eq} = E_1 + E_2 + \dots \qquad r_{eq} = r_1 + r_2 + \dots$$

Intérêt : obtenir une **tension plus grande**.

### En parallèle

Pour $n$ générateurs **identiques** en parallèle :

$$E_{eq} = E \qquad r_{eq} = \dfrac{r}{n}$$

Intérêt : obtenir de **grandes intensités**, car la résistance interne diminue. On le fait beaucoup moins souvent en pratique.

## L'astuce d'Amina

Série : les f.é.m. et les résistances internes s'**additionnent**. Parallèle : la f.é.m. ne change pas, la résistance interne est **divisée** par $n$.

Respecte le sens des piles : une pile à l'envers retire de la tension au lieu d'en ajouter.

## À retenir

- Série et concordance : $E_{eq} = \sum E$ et $r_{eq} = \sum r$.
- Parallèle (identiques) : $E_{eq} = E$ et $r_{eq} = r/n$.
- Série : plus de tension. Parallèle : plus de courant.

## Exercices

### QCM

Trois piles identiques de 1,5 V montées en série et en concordance donnent :

- [ ] 1,5 V
- [x] 4,5 V
- [ ] 0,5 V

> Explication : $3 \times 1{,}5 = 4{,}5$ V.

### Vrai ou faux

Trois piles identiques en parallèle ont une f.é.m. égale à trois fois celle d'une pile.

Réponse : faux

> Explication : la f.é.m. reste égale à celle d'une pile.

### Calcul

Calcule la f.é.m. d'une association de 4 piles de 1,5 V ($r = 0{,}40\ \Omega$ chacune) en série et en concordance.

Réponse : 6,0 V
Marge : 2 %

> Explication : $E_{eq} = 4 \times 1{,}5 = 6{,}0$ V (et $r_{eq} = 1{,}6\ \Omega$).

### Problème

On associe en série et en concordance $(E_1 = 9\ \text{V}\,;\ r_1 = 1\ \Omega)$ et $(E_2 = 6\ \text{V}\,;\ r_2 = 2\ \Omega)$. Calcule $E_{eq}$, $r_{eq}$, $I_{cc}$ et la tension pour $I = 1$ A.

#### Étape 1

$E_{eq} = 15$ V et $r_{eq} = 3\ \Omega$.

#### Étape 2

$I_{cc} = \dfrac{15}{3} = 5$ A.

#### Étape 3

$U = 15 - 3 \times 1 = 12$ V.

---
titre: L’association de conducteurs ohmiques
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 9
ordre: 2
---

## Objectifs

- Définir un dipôle équivalent.
- Établir et utiliser la résistance équivalente en série et en parallèle.

## Cours

### Au départ

Un électricien a besoin d'une résistance de 150 Ω, mais il n'a que des résistances de 100 Ω. En les associant, il peut en fabriquer.

### Le dipôle équivalent

Un **dipôle équivalent** à une association est un dipôle unique qui, sous la même tension, est traversé par le même courant. Pour des conducteurs ohmiques, c'est un conducteur ohmique de résistance $R_{eq}$.

### En série

Même intensité, tensions qui s'additionnent : $U = U_1 + U_2 = (R_1 + R_2)\,I$.

$$R_{eq} = R_1 + R_2 + R_3 + \dots$$

### En parallèle (dérivation)

Même tension, intensités qui s'additionnent : $I = I_1 + I_2 = U\left(\dfrac{1}{R_1} + \dfrac{1}{R_2}\right)$.

$$\dfrac{1}{R_{eq}} = \dfrac{1}{R_1} + \dfrac{1}{R_2} + \dots \qquad G_{eq} = G_1 + G_2 + \dots$$

Pour deux résistances : $R_{eq} = \dfrac{R_1 R_2}{R_1 + R_2}$. Le résultat est plus petit que la plus petite des résistances.

## L'astuce d'Amina

Série : on additionne les **résistances**. Parallèle : on additionne les **conductances**.

Dans un montage mixte, réduis d'abord les groupes en parallèle, puis additionne les résistances en série.

## À retenir

- Série : $R_{eq} = \sum R_i$.
- Parallèle : $1/R_{eq} = \sum 1/R_i$.
- En parallèle, $R_{eq}$ est inférieure à chaque résistance.

## Exercices

### QCM

Deux résistances de 100 Ω en parallèle ont pour résistance équivalente :

- [ ] 200 Ω
- [x] 50 Ω
- [ ] 100 Ω

> Explication : $\dfrac{100 \times 100}{200} = 50\ \Omega$.

### Vrai ou faux

La résistance équivalente de deux résistances en parallèle est plus grande que chacune d'elles.

Réponse : faux

> Explication : elle est plus petite que la plus petite.

### Calcul

Calcule la résistance équivalente de trois conducteurs ohmiques de 100 Ω, 220 Ω et 330 Ω en série.

Réponse : 650 Ω
Marge : 2 %

> Explication : $100 + 220 + 330 = 650\ \Omega$.

### Problème

Une source de 12 V alimente $R_1 = 100\ \Omega$ en série avec l'association de $R_2 = 300\ \Omega$ et $R_3 = 600\ \Omega$ en parallèle. Calcule $R_{eq}$, l'intensité principale, la tension aux bornes de $R_1$ et les intensités dans $R_2$ et $R_3$.

#### Étape 1

$R_{23} = \dfrac{300 \times 600}{900} = 200\ \Omega$, donc $R_{eq} = 100 + 200 = 300\ \Omega$.

#### Étape 2

$I = \dfrac{12}{300} = 0{,}040$ A ; $U_1 = 100 \times 0{,}040 = 4{,}0$ V, donc $U_{23} = 8{,}0$ V.

#### Étape 3

$I_2 = \dfrac{8{,}0}{300} \approx 26{,}7$ mA et $I_3 = \dfrac{8{,}0}{600} \approx 13{,}3$ mA ; leur somme fait bien 40 mA.

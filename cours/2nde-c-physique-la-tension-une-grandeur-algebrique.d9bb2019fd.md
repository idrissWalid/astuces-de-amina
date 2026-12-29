---
titre: La tension : une grandeur algébrique
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 6
ordre: 3
---

## Objectifs

- Énoncer l'additivité des tensions en série et l'unicité en dérivation.
- Exprimer une tension comme différence de potentiel.
- Définir la masse d'un circuit.

## Cours

### Au départ

Dans un circuit alimenté par une batterie, chaque dipôle « prend » une partie de la tension. La somme de ces parties est égale à la tension de la batterie.

### Dipôles en série

**Additivité des tensions** : la tension aux bornes d'un ensemble de dipôles en série est égale à la somme des tensions aux bornes de chaque dipôle.

$$U_{AC} = U_{AB} + U_{BC}$$

### Dipôles en dérivation

**Unicité de la tension** : les dipôles montés en dérivation ont la même tension à leurs bornes.

### Le potentiel et la masse

À chaque point on associe un **potentiel** électrique $V$ (en volts). La tension est une différence de potentiel :

$$U_{AB} = V_A - V_B$$

La **masse** (symbole ⏚) est le point choisi comme référence, de potentiel $0$ V. Les tensions mesurées à l'oscillographe sont repérées par rapport à la masse.

### Tension et sens du courant

Dans un dipôle **passif**, le courant entre par la borne $A$ et sort par la borne $B$ : on a alors $U_{AB} > 0$.

## L'astuce d'Amina

Pour vérifier une mesure en série, additionne les tensions : tu dois retrouver la tension du générateur.

Avec les potentiels : $U_{AB} + U_{BC} = (V_A - V_B) + (V_B - V_C) = V_A - V_C$.

## À retenir

- Série : les tensions s'additionnent.
- Dérivation : même tension.
- $U_{AB} = V_A - V_B$ ; la masse est à 0 V.

## Exercices

### QCM

Deux lampes en dérivation sont alimentées par une pile. La tension à leurs bornes est :

- [ ] la moitié de celle de la pile
- [x] la même pour les deux
- [ ] nulle

> Explication : c'est l'unicité de la tension en dérivation.

### Vrai ou faux

Le potentiel de la masse est toujours égal à 0 V.

Réponse : vrai

> Explication : la masse est le point de référence que l'on choisit.

### Calcul

Une source de 12,0 V alimente trois dipôles en série. Les tensions aux bornes des deux premiers valent 3,2 V et 4,5 V. Calcule la tension aux bornes du troisième.

Réponse : 4,3 V
Marge : 2 %

> Explication : $U_3 = 12{,}0 - 3{,}2 - 4{,}5 = 4{,}3$ V.

### Problème

Dans un circuit série, la masse est en $N$. Les potentiels sont $V_P = 9{,}0$ V, $V_A = 6{,}2$ V (après une lampe), $V_B = 5{,}5$ V (après un conducteur ohmique) et $V_N = 0$ (après une diode). Calcule les trois tensions et vérifie l'additivité.

#### Étape 1

Lampe : $U_{PA} = 9{,}0 - 6{,}2 = 2{,}8$ V.

#### Étape 2

Conducteur ohmique : $U_{AB} = 6{,}2 - 5{,}5 = 0{,}7$ V. Diode : $U_{BN} = 5{,}5 - 0 = 5{,}5$ V.

#### Étape 3

Somme : $2{,}8 + 0{,}7 + 5{,}5 = 9{,}0$ V $= U_{PN}$ : l'additivité est vérifiée.

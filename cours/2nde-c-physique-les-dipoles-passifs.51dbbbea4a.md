---
titre: Les dipôles passifs
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 8
ordre: 1
---

## Objectifs

- Définir un dipôle passif, symétrique ou non.
- Définir la caractéristique d'un dipôle.
- Distinguer utilisation en direct et en inverse, et connaître les limites d'utilisation.

## Cours

### Au départ

Une lampe, un fer à repasser, une résistance chauffante : ces appareils reçoivent de l'énergie électrique et ne peuvent pas en fournir. Ce sont des dipôles passifs.

### Dipôle passif

Un **dipôle** est un composant à deux bornes. Il est **passif** s'il ne fournit pas d'énergie électrique au circuit : il en reçoit. Exemples : conducteur ohmique, lampe à incandescence, diode, DEL, résistance chauffante.

### Dipôle symétrique

Un dipôle est **symétrique** si son comportement ne dépend pas du sens de branchement (conducteur ohmique, lampe). Il est **non symétrique** sinon (diode, DEL), et son sens de branchement est imposé.

### La caractéristique

La **caractéristique** d'un dipôle est la courbe $I = f(U)$ ou $U = g(I)$ qui traduit son comportement dans un circuit. Un dipôle est **linéaire** si sa caractéristique est une droite passant par l'origine.

### En direct ou en inverse

- **Direct** : le courant passe dans le sens permis par le dipôle ($U_{AB} > 0$ avec $A$ vers l'anode pour une diode).
- **Inverse** : le dipôle est branché à l'envers.

### Limites d'utilisation

Chaque dipôle porte des valeurs à ne pas dépasser, imprimées sur le composant (puissance maximale, courant maximal, tension maximale). Au-delà, il chauffe, change de propriétés ou se détruit.

$$P_{max} = U \times I$$

## L'astuce d'Amina

Si une valeur nominale est « 1/4 W », ne laisse pas la puissance dépasser 0,25 W, sinon le composant chauffe et brûle.

Un dipôle non symétrique doit être branché dans le bon sens, sinon il peut ne pas fonctionner, voire se détruire.

## À retenir

- Passif : il reçoit de l'énergie électrique.
- Symétrique : indifférent au sens de branchement.
- Caractéristique : $I = f(U)$ ; linéaire : droite par l'origine.

## Exercices

### QCM

Lequel de ces dipôles est non symétrique ?

- [ ] Le conducteur ohmique
- [x] La diode
- [ ] La lampe à incandescence

> Explication : elle ne laisse passer le courant que dans un sens.

### Vrai ou faux

Un dipôle passif peut fournir de l'énergie électrique à un circuit.

Réponse : faux

> Explication : il en reçoit, c'est ce qui le définit.

### Calcul

Un conducteur ohmique de 100 Ω supporte au plus 0,5 W. Calcule l'intensité maximale qui peut le traverser, en mA.

Réponse : 70,7 mA
Marge : 2 %

> Explication : $P = RI^2$, donc $I = \sqrt{\dfrac{0{,}5}{100}} \approx 0{,}0707$ A.

### Problème

Un conducteur ohmique de 220 Ω porte l'indication « 1/4 W ». Quelle tension maximale peut-on lui appliquer ? Quelle intensité le traverse alors ?

#### Étape 1

$P = \dfrac{U^2}{R}$, donc $U_{max} = \sqrt{P R} = \sqrt{0{,}25 \times 220} \approx 7{,}42$ V.

#### Étape 2

$I_{max} = \dfrac{U_{max}}{R} = \dfrac{7{,}42}{220} \approx 33{,}7$ mA.

#### Étape 3

Au-delà de 7,4 V, il chauffe plus que ce que supporte le composant.

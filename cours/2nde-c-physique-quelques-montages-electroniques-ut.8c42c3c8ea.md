---
titre: Quelques montages électroniques utilisant un transistor
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 11
ordre: 3
---

## Objectifs

- Réaliser et schématiser un montage d'allumage automatique et un détecteur d'incendie.
- Expliquer leur fonctionnement.

## Cours

### Au départ

Dans beaucoup de rues, les réverbères s'allument tout seuls à la tombée de la nuit. Dans un marché, un détecteur peut déclencher une alarme quand la température monte brusquement.

### L'allumage automatique

On utilise une **photorésistance (LDR)**, dont la résistance diminue quand elle reçoit plus de lumière. Montage : une résistance $R_1$ entre le $+$ de l'alimentation et la base ; la LDR entre la base et la masse ; la lampe dans le circuit du collecteur.

- **Jour** : la LDR a une faible résistance, $U_{BE} = U_{CC}\dfrac{R_{LDR}}{R_1 + R_{LDR}}$ est inférieure à 0,6 V. Le transistor est bloqué, la lampe est éteinte.
- **Nuit** : la LDR a une grande résistance, $U_{BE}$ atteint 0,6 V, le transistor devient passant puis saturé : la lampe s'allume.

### Le détecteur d'incendie

On remplace la LDR par une **thermistance CTN** (résistance qui diminue quand la température monte), placée entre le $+$ et la base, avec une résistance fixe entre la base et la masse. Une sonnerie ou une lampe est dans le circuit du collecteur.

- **Température normale** : la CTN a une grande résistance, $U_{BE} < 0{,}6$ V, transistor bloqué.
- **Incendie** : la résistance de la CTN chute, $U_{BE}$ dépasse le seuil, le transistor sature et l'alarme se déclenche.

### La sécurité

On respecte la polarité du transistor, on limite $I_B$ avec une résistance, et on travaille sous basse tension.

## L'astuce d'Amina

Le transistor est un interrupteur commandé par la base : pas assez de tension sur la base, il ne conduit pas ; assez de tension, il s'ouvre au courant.

Compare toujours $U_{BE}$ à 0,6 V pour savoir si le transistor est bloqué.

## À retenir

- LDR : résistance qui diminue avec la lumière ; CTN : résistance qui diminue avec la température.
- Bloqué : $U_{BE} < 0{,}6$ V. Passant : $U_{BE} \approx 0{,}6$ V.
- Le transistor commande l'utilisation.

## Exercices

### QCM

Dans le détecteur d'incendie, la résistance de la CTN :

- [ ] augmente quand la température augmente
- [x] diminue quand la température augmente
- [ ] ne dépend pas de la température

> Explication : c'est ce qui fait passer la tension de base au-dessus du seuil.

### Vrai ou faux

Dans l'allumage automatique, le jour, le transistor est bloqué.

Réponse : vrai

> Explication : la LDR a une faible résistance, $U_{BE}$ est inférieure à 0,6 V.

### Calcul

Dans le montage d'allumage ($U_{CC} = 9{,}0$ V ; $R_1 = 4{,}7$ kΩ), la LDR a une résistance de 100 Ω en plein jour. Calcule la tension $U_{BE}$ du diviseur (sans courant de base).

Réponse : 0,19 V
Marge : 3 %

> Explication : $U = 9{,}0 \times \dfrac{100}{4700 + 100} \approx 0{,}19$ V, inférieure à 0,6 V : le transistor est bloqué.

### Problème

Même montage, $\beta = 100$. La lampe a une résistance de 100 Ω sous 9,0 V. La nuit, la LDR vaut 1 MΩ. Détermine si le transistor est saturé et précise ce que fait la lampe.

#### Étape 1

$I_{sat} = \dfrac{9{,}0}{100} = 90$ mA.

#### Étape 2

$I_B \approx \dfrac{9{,}0 - 0{,}6}{4700} \approx 1{,}79$ mA, donc $\beta I_B \approx 179$ mA.

#### Étape 3

$179 > 90$ mA : le transistor est saturé et la lampe est allumée à pleine puissance.

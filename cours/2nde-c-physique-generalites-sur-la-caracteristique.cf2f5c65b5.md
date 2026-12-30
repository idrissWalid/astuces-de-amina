---
titre: Généralités sur la caractéristique
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 8
ordre: 2
---

## Objectifs

- Lister le matériel nécessaire au tracé d'une caractéristique.
- Schématiser un montage potentiométrique et expliquer son rôle.

## Cours

### Au départ

Pour tracer la caractéristique d'un dipôle, il faut lui appliquer des tensions qui varient, depuis zéro jusqu'à une valeur maximale, et mesurer chaque fois le courant.

### Le matériel

- un générateur de tension continue (pile, alimentation) ;
- un **rhéostat** ou un **potentiomètre** ;
- un voltmètre et un ampèremètre ;
- le dipôle étudié, un interrupteur, des fils ;
- parfois un conducteur ohmique de **protection**.

### Le montage potentiométrique

Le rhéostat est branché **aux bornes du générateur**, sur ses deux extrémités. Le dipôle est relié au curseur et à une extrémité. La tension aux bornes du dipôle peut varier **de zéro** à la tension du générateur :

$$U_{dipôle} = U_{générateur} \times \dfrac{\text{partie utilisée de la résistance}}{\text{résistance totale}}$$

### La différence avec le montage en rhéostat

Si le rhéostat est monté simplement en série, la tension ne descend jamais jusqu'à zéro. Le montage potentiométrique est préféré pour explorer toute la caractéristique.

### Les branchements

- **Ampèremètre en série** avec le dipôle.
- **Voltmètre en dérivation** aux bornes du dipôle.
- Le curseur est au départ en position de **tension nulle**.

### Sécurité

On surveille l'échauffement, on ne dépasse pas les valeurs maximales, et on ventile si besoin.

## L'astuce d'Amina

Avant de fermer l'interrupteur, vérifie la position du curseur : il doit être du côté « tension nulle ».

Un dipôle comme une DEL doit toujours être protégé par une résistance en série.

## À retenir

- Potentiomètre : tension réglable de 0 à $U_{max}$.
- Ampèremètre en série, voltmètre en dérivation.
- Commencer à tension nulle.

## Exercices

### QCM

Un montage potentiométrique permet d'obtenir pour le dipôle une tension :

- [ ] toujours supérieure à celle du générateur
- [x] réglable de zéro à la tension du générateur
- [ ] toujours égale à celle du générateur

> Explication : c'est son intérêt.

### Vrai ou faux

Le voltmètre se branche en série avec le dipôle.

Réponse : faux

> Explication : il se branche en dérivation, aux bornes du dipôle.

### Calcul

Un potentiomètre est alimenté sous 9,0 V. Le curseur est placé au quart de la résistance totale, du côté de la masse. Calcule la tension de sortie.

Réponse : 2,25 V
Marge : 2 %

> Explication : $U = 9{,}0 \times \dfrac{1}{4} = 2{,}25$ V.

### Problème

On veut tracer la caractéristique d'une DEL rouge, de tension de fonctionnement 2,0 V à 20 mA, avec une pile de 9,0 V. Détermine la résistance de protection et vérifie l'intensité avec une valeur normalisée de 390 Ω.

#### Étape 1

La résistance de protection reçoit $9{,}0 - 2{,}0 = 7{,}0$ V.

#### Étape 2

$R = \dfrac{7{,}0}{0{,}020} = 350\ \Omega$ ; on choisit la valeur normalisée 390 Ω.

#### Étape 3

$I = \dfrac{7{,}0}{390} \approx 17{,}9$ mA, inférieure à 20 mA : la DEL est protégée.

---
titre: Les générateurs
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 10
ordre: 1
---

## Objectifs

- Définir la force électromotrice et le générateur idéal.
- Tracer la caractéristique d'une pile et en déduire $E$ et $r$.
- Établir et utiliser la loi d'Ohm pour un générateur.

## Cours

### Au départ

Une pile de lampe de poche neuve éclaire fort. Usée, elle donne une lumière faible, même si on mesure presque la même tension à vide. Sa résistance interne a augmenté.

### Force électromotrice

La **force électromotrice** (f.é.m.) $E$ d'un générateur est la tension entre ses bornes quand il ne débite aucun courant ($I = 0$). Unité : le volt.

### Le générateur idéal

Un générateur idéal fournit une tension constante $E$ quelle que soit l'intensité. Sa caractéristique est une droite horizontale. Dans la pratique, il n'existe pas.

### Un générateur linéaire : la pile

Sa caractéristique $U_{PN} = f(I)$ est une **droite décroissante** :

$$U_{PN} = E - r\,I$$

- $E$ : ordonnée à l'origine, f.é.m. ;
- $r$ : **résistance interne**, en ohms, égale à l'opposé de la pente.

C'est la **loi d'Ohm pour un générateur**. On l'appelle dipôle **actif**, car il fournit de l'énergie, au contraire d'un dipôle passif.

### L'intensité de court-circuit

C'est l'intensité quand on relie directement les deux bornes ($U = 0$) :

$$I_{cc} = \dfrac{E}{r}$$

On ne mesure pas $I_{cc}$ avec une pile : le courant est dangereux et la pile se détériore vite.

## L'astuce d'Amina

La tension aux bornes d'une pile **baisse** quand le courant augmente : c'est l'effet de la résistance interne.

Pour trouver $E$ et $r$, prends deux points de la droite : la pente donne $-r$, et on en déduit $E$.

## À retenir

- $U_{PN} = E - rI$.
- $E$ : tension à vide. $r$ : opposé de la pente.
- $I_{cc} = E/r$ (à ne pas mesurer).

## Exercices

### QCM

La f.é.m. d'une pile est la tension mesurée à ses bornes quand :

- [x] aucun courant ne circule
- [ ] elle est en court-circuit
- [ ] elle alimente une lampe

> Explication : $U = E$ pour $I = 0$.

### Vrai ou faux

Quand le courant débité augmente, la tension aux bornes d'une pile augmente.

Réponse : faux

> Explication : $U = E - rI$ diminue.

### Calcul

Une batterie de moto a pour f.é.m. 12 V et pour résistance interne 0,05 Ω. Calcule sa tension quand elle débite 10 A.

Réponse : 11,5 V
Marge : 2 %

> Explication : $U = 12 - 0{,}05 \times 10 = 11{,}5$ V.

### Problème

Pour une pile, on mesure (0,10 A ; 4,35 V) et (0,50 A ; 3,75 V). Détermine $E$, $r$, $I_{cc}$ et la tension pour 0,30 A.

#### Étape 1

$r = \dfrac{4{,}35 - 3{,}75}{0{,}50 - 0{,}10} = 1{,}5\ \Omega$.

#### Étape 2

$E = 4{,}35 + 1{,}5 \times 0{,}10 = 4{,}5$ V ; $I_{cc} = \dfrac{4{,}5}{1{,}5} = 3{,}0$ A.

#### Étape 3

$U = 4{,}5 - 1{,}5 \times 0{,}30 = 4{,}05$ V.

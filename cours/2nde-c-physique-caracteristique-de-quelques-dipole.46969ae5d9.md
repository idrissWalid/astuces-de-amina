---
titre: Caractéristique de quelques dipôles passifs
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 8
ordre: 3
---

## Objectifs

- Tracer et exploiter les caractéristiques du conducteur ohmique, de la lampe, de la diode au silicium et de la diode Zener.
- Définir la tension de seuil et la tension Zener, et linéariser une caractéristique.

## Cours

### Le conducteur ohmique

Sa caractéristique est une **droite passant par l'origine** : il est linéaire et symétrique. Le rapport $U/I$ est constant, c'est sa résistance.

### La lampe à incandescence

La courbe est symétrique mais **non linéaire** : le rapport $U/I$ augmente avec $U$, car la résistance du filament augmente avec sa température.

### La diode au silicium

Elle est **non symétrique** : en direct, elle ne conduit qu'à partir d'une **tension de seuil** $U_s \approx 0{,}6$ V ; en inverse, elle ne laisse pas passer le courant.

### La linéarisation

On remplace la courbe par deux segments de droite :

$$I = 0 \ \ (U < U_s) \qquad I = \dfrac{U - U_s}{r} \ \ (U > U_s)$$

$r$ est la résistance dynamique de la diode en direct.

- **Diode parfaite** : tension de seuil nulle ; sa caractéristique est formée des demi-axes.
- **Diode idéale à tension de seuil** : $r = 0$ ; la tension reste égale à $U_s$ en direct.

### La diode Zener

En direct, elle se comporte comme une diode. En **inverse**, elle conduit quand la tension atteint la **tension Zener** $U_Z$ : la tension reste alors à peu près égale à $U_Z$ pour de larges variations du courant. Utilisation : **stabiliser** une tension.

### Utilisations d'une diode

Redresser un courant alternatif, protéger un circuit d'une inversion de polarité, signaliser (DEL), stabiliser une tension (Zener).

## L'astuce d'Amina

Droite par l'origine : linéaire. Courbe symétrique : le sens du branchement ne compte pas. Courbe qui ne passe pas par les deux quadrants : non symétrique.

Ne calcule pas une résistance avec une diode : utilise la tension de seuil.

## À retenir

- Conducteur ohmique : droite par l'origine.
- Lampe : non linéaire, résistance qui augmente avec la température.
- Diode : seuil $U_s \approx 0{,}6$ V (silicium) ; Zener : $U_Z$ en inverse.

## Exercices

### QCM

Quelle caractéristique est une droite passant par l'origine ?

- [x] Celle du conducteur ohmique
- [ ] Celle de la lampe à incandescence
- [ ] Celle de la diode au silicium

> Explication : c'est un dipôle linéaire et symétrique.

### Vrai ou faux

La diode Zener est utilisée pour stabiliser une tension.

Réponse : vrai

> Explication : en inverse, la tension à ses bornes reste voisine de $U_Z$.

### Calcul

Une diode au silicium linéarisée a pour tension de seuil 0,60 V et pour résistance dynamique 4,0 Ω. Calcule l'intensité pour $U = 0{,}80$ V.

Réponse : 50 mA
Marge : 2 %

> Explication : $I = \dfrac{0{,}80 - 0{,}60}{4{,}0} = 0{,}050$ A.

### Problème

On relève pour une lampe : (1,0 V ; 0,10 A), (2,0 V ; 0,15 A), (4,0 V ; 0,22 A), (6,0 V ; 0,28 A). Calcule $U/I$ pour chaque point et conclus.

#### Étape 1

$10\ \Omega$ ; $13{,}3\ \Omega$ ; $18{,}2\ \Omega$ ; $21{,}4\ \Omega$.

#### Étape 2

Le rapport $U/I$ n'est pas constant : la caractéristique n'est pas une droite passant par l'origine.

#### Étape 3

La lampe est un dipôle non linéaire : sa résistance augmente quand le filament chauffe.

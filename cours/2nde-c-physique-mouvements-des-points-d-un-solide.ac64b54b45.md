---
titre: Mouvements des points d’un solide
classes: [2nde C]
matiere: physique
domaine: Mécanique
chapitre: 1
ordre: 7
---

## Objectifs

- Utiliser l'abscisse curviligne et l'abscisse angulaire.
- Définir la vitesse angulaire.
- Donner les caractéristiques d'un mouvement circulaire uniforme.

## Cours

### Au départ

La meule d'un moulin à grains tourne régulièrement. Un grain posé près du bord va plus vite qu'un grain près du centre, mais les deux font un tour dans le même temps.

### Les abscisses

Sur un cercle de rayon $R$ :

- l'**abscisse curviligne** $s$ est la longueur de l'arc parcouru depuis l'origine (en m) ;
- l'**abscisse angulaire** $\alpha$ est l'angle balayé (en radians).

$$s = R\,\alpha$$

$180° = \pi$ rad.

### La vitesse angulaire

$$\omega = \dfrac{\Delta\alpha}{\Delta t} \quad (\text{rad/s})$$

### Le mouvement circulaire uniforme (MCU)

La trajectoire est un cercle et $\omega$ est constante. Alors :

$$v = R\,\omega \qquad \alpha = \omega t + \alpha_0 \qquad s = vt + s_0$$

La valeur de la vitesse est constante, mais le vecteur vitesse change de direction : il est toujours tangent au cercle.

### Période et fréquence

$$T = \dfrac{2\pi}{\omega} \qquad f = \dfrac{1}{T}$$

$T$ en secondes, $f$ en hertz (Hz). Pour une vitesse de rotation de $N$ tours par minute : $\omega = \dfrac{2\pi N}{60}$.

## L'astuce d'Amina

Convertis toujours les angles en **radians** et les tours par minute en rad/s avant d'utiliser $v = R\omega$.

Un tour complet fait $2\pi$ rad, soit $360°$.

## À retenir

- $s = R\alpha$ et $v = R\omega$.
- MCU : $\omega$ constante, $v$ constante en valeur, direction qui change.
- $T = 2\pi/\omega$ et $f = 1/T$.

## Exercices

### QCM

Dans un mouvement circulaire uniforme, le vecteur vitesse est :

- [ ] constant
- [x] de valeur constante mais de direction variable
- [ ] nul

> Explication : il reste tangent au cercle, donc sa direction change à chaque instant.

### Vrai ou faux

Deux points d'une meule en rotation, à des distances différentes de l'axe, ont la même vitesse angulaire.

Réponse : vrai

> Explication : ils font le même angle dans le même temps ; leurs vitesses linéaires sont différentes, car $v = R\omega$.

### Calcul

La poulie d'un moulin, de rayon 0,10 m, tourne à 600 tours par minute. Calcule la vitesse de la courroie qui l'entoure, en m/s.

Réponse : 6,28 m/s
Marge : 2 %

> Explication : $\omega = \dfrac{2\pi \times 600}{60} \approx 62{,}8$ rad/s, donc $v = 0{,}10 \times 62{,}8 \approx 6{,}28$ m/s.

### Problème

Un vélo roule à vitesse constante de 18 km/h. Ses roues ont pour rayon 0,35 m. Calcule la vitesse angulaire d'une roue, sa période, et le nombre de tours qu'elle fait en une minute.

#### Étape 1

$v = 18/3{,}6 = 5{,}0$ m/s, donc $\omega = \dfrac{v}{R} = \dfrac{5{,}0}{0{,}35} \approx 14{,}3$ rad/s.

#### Étape 2

$T = \dfrac{2\pi}{\omega} \approx 0{,}44$ s.

#### Étape 3

En 60 s, le vélo parcourt 300 m. Un tour fait $2\pi \times 0{,}35 \approx 2{,}20$ m, donc la roue fait $\dfrac{300}{2{,}20} \approx 136$ tours.

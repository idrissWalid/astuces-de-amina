---
titre: Point de fonctionnement d’un circuit
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 10
ordre: 3
---

## Objectifs

- Définir le point de fonctionnement d'un circuit.
- Utiliser la loi de Pouillet.
- Déterminer graphiquement un point de fonctionnement avec un dipôle non linéaire.

## Cours

### Au départ

Quand on branche une ampoule aux bornes de deux piles, elle ne reçoit ni la tension à vide, ni un courant infini : elle atteint un état de fonctionnement bien précis.

### Le point de fonctionnement

C'est le couple $(U_F\,;\,I_F)$ qui vérifie à la fois la caractéristique du générateur et celle du dipôle passif branché à ses bornes. Graphiquement, c'est le **point d'intersection** des deux courbes. Il doit rester dans le domaine de fonctionnement des appareils.

### Un générateur et un conducteur ohmique

Le conducteur ohmique impose $U = RI$ et le générateur $U = E - rI$ :

$$I = \dfrac{E}{R + r} \qquad U = R\,I$$

### La loi de Pouillet

Pour un circuit série comportant des générateurs en série et en concordance et des conducteurs ohmiques :

$$I = \dfrac{\sum E}{\sum R + \sum r}$$

### Un dipôle non linéaire

On ne peut pas résoudre par le calcul simple. On trace sur le même graphe la caractéristique du dipôle et celle du générateur $U = E - rI$ (une droite) ; leur intersection donne $(U_F\,;\,I_F)$.

## L'astuce d'Amina

Commence toujours par le cas le plus simple : une pile et un conducteur ohmique.

N'oublie pas la résistance interne de la pile dans le dénominateur : $R + r$, pas seulement $R$.

## À retenir

- Point de fonctionnement : intersection des deux caractéristiques.
- $I = E/(R + r)$ pour une pile et un conducteur ohmique.
- Dipôle non linéaire : résolution graphique.

## Exercices

### QCM

Dans la loi de Pouillet, le dénominateur contient :

- [ ] seulement la résistance extérieure
- [x] la résistance extérieure et la résistance interne
- [ ] la f.é.m.

> Explication : $I = \dfrac{E}{R + r}$.

### Vrai ou faux

Le point de fonctionnement est le point d'intersection des caractéristiques du générateur et du dipôle.

Réponse : vrai

> Explication : il vérifie à la fois les deux caractéristiques.

### Calcul

Un générateur ($E = 9{,}0$ V ; $r = 1{,}0\ \Omega$) alimente un conducteur ohmique de 8,0 Ω. Calcule l'intensité.

Réponse : 1,0 A
Marge : 2 %

> Explication : $I = \dfrac{9{,}0}{8{,}0 + 1{,}0} = 1{,}0$ A.

### Problème

Trois piles de 1,5 V ($r = 0{,}5\ \Omega$ chacune), en série et en concordance, alimentent une ampoule de résistance 7,5 Ω. Calcule $I$, la tension aux bornes de l'ampoule, la puissance reçue par l'ampoule et la puissance perdue dans les piles. Puis détermine le point de fonctionnement d'un générateur ($E = 6$ V ; $r = 9\ \Omega$) avec une lampe dont la caractéristique passe par (0,15 A ; 2,0 V) et (0,22 A ; 4,0 V).

#### Étape 1

$E_{eq} = 4{,}5$ V et $r_{eq} = 1{,}5\ \Omega$, donc $I = \dfrac{4{,}5}{7{,}5 + 1{,}5} = 0{,}50$ A.

#### Étape 2

$U = 7{,}5 \times 0{,}50 = 3{,}75$ V ; $P_{ampoule} = 3{,}75 \times 0{,}50 = 1{,}875$ W ; $P_{piles} = 1{,}5 \times 0{,}50^2 = 0{,}375$ W.

#### Étape 3

Pour le générateur $U = 6 - 9I$ : on trace la droite sur le graphe de la lampe. Elle coupe la courbe vers $I \approx 0{,}22$ A et $U \approx 4{,}0$ V.

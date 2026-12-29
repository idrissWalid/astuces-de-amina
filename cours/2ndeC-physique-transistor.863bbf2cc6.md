---
titre: Le transistor, un amplificateur
classes: [2nde C]
matiere: physique
domaine: Électricité
chapitre: 11
ordre: 2
---

## Objectifs

- Décrire un transistor et identifier ses pôles.
- Mettre en évidence l'influence du courant de base sur le courant de collecteur.
- Expliquer ses deux domaines de fonctionnement et le coefficient $β$.

## Cours

### Au départ

Dans un poste radio, un chargeur ou une lampe à détection de mouvement, un petit composant à trois pattes joue le rôle d'amplificateur : le transistor.

### La description

Un transistor a trois pôles :

- l'**émetteur** $E$ ;
- la **base** $B$ ;
- le **collecteur** $C$.

Il en existe deux types : **NPN** (la flèche de l'émetteur sort) et PNP (la flèche entre ; cité seulement). Il se polarise avec soin : un mauvais branchement le détruit.

### Le montage

Deux circuits : le circuit de **base** (avec une résistance $R_B$) et le circuit de **collecteur** (avec le dipôle d'utilisation, par exemple une lampe ou une résistance $R_C$). Le courant de base $I_B$, très petit, commande le courant de collecteur $I_C$.

### Les domaines de fonctionnement

Il ne conduit que si $U_{BE}$ dépasse la **tension de seuil**, voisine de 0,6 V pour un transistor au silicium.

- **Régime linéaire** (amplificateur) : $I_C$ proportionnel à $I_B$ :

$$I_C = β\,I_B$$

$β$ est le **gain en courant** (coefficient d'amplification), souvent entre 100 et 300.

- **Régime de saturation** : $I_C$ ne peut plus augmenter, il reste égal à l'**intensité de saturation** $I_{sat}$. Le transistor se comporte comme un interrupteur fermé.

Pour $I_B = 0$, il est **bloqué** et se comporte comme un interrupteur ouvert.

### La caractéristique

La courbe $I_C = f(I_B)$ est une droite passant par l'origine, puis un palier horizontal au niveau de $I_{sat}$.

## L'astuce d'Amina

Pour savoir si un transistor est saturé, calcule $β I_B$ et compare avec l'$I_{sat}$ permis par le circuit : si $β I_B > I_{sat}$, il est saturé.

Les courants de base sont de l'ordre du microampère ou du milliampère : fais attention aux unités.

## À retenir

- Trois pôles : émetteur, base, collecteur.
- Régime linéaire : $I_C = β I_B$ ; saturation : $I_C = I_{sat}$.
- Tension de seuil $U_{BE} \approx 0{,}6$ V.

## Exercices

### QCM

Dans le régime linéaire d'un transistor, on a :

- [ ] $I_C = I_B$
- [x] $I_C = β I_B$
- [ ] $I_C = 0$

> Explication : le courant de collecteur est proportionnel au courant de base.

### Vrai ou faux

En régime de saturation, le courant de collecteur continue d'augmenter proportionnellement au courant de base.

Réponse : faux

> Explication : il reste égal à $I_{sat}$.

### Calcul

Un transistor a un gain $β = 150$ et un courant de base de 40 µA. Calcule le courant de collecteur, en mA.

Réponse : 6,0 mA
Marge : 2 %

> Explication : $I_C = 150 \times 40 \times 10^{-6} = 6{,}0 \times 10^{-3}$ A.

### Problème

Un transistor ($β = 150$) commande une résistance $R_C = 1{,}0$ kΩ sous $U_{CC} = 9{,}0$ V. Calcule $I_{sat}$ (en négligeant la tension résiduelle), la valeur de $I_B$ à partir de laquelle le transistor sature, et $R_B$ pour avoir $I_B = 100\ \mu$A depuis la même alimentation.

#### Étape 1

$I_{sat} \approx \dfrac{9{,}0}{1000} = 9{,}0$ mA.

#### Étape 2

Saturation à partir de $I_B = \dfrac{9{,}0 \times 10^{-3}}{150} = 60\ \mu$A. Pour 100 µA, le transistor est saturé et $I_C = 9{,}0$ mA.

#### Étape 3

$R_B = \dfrac{9{,}0 - 0{,}6}{100 \times 10^{-6}} = 84\ \text{k}\Omega$.

# Algorithme d’Uzawa pour l’optimisation sous contraintes

## Contexte académique

Ce projet a été réalisé dans le cadre du module **MASD (Mathématiques Avancées et Sciences de Données)**.

L’objectif est d’étudier l’**algorithme d’Uzawa**, une méthode primal-dual classique pour la résolution de problèmes d’optimisation sous contraintes. L’étude combine analyse théorique et expérimentation numérique afin d’évaluer l’influence :

* de la méthode de résolution du problème primal,
* de la stratégie de mise à jour duale,
* du choix des paramètres de l’algorithme.

Une attention particulière est portée aux **propriétés de convergence**, à la **sensibilité aux paramètres**, ainsi qu’à la **robustesse vis-à-vis de l’initialisation**.

---

# Cadre théorique

## Problème d’optimisation sous contraintes

On considère un problème de la forme :

**minimiser**

$f(x)$

**sous la contrainte**

$g(x) = 0$

où :

* $f : \mathbb{R}^n \rightarrow \mathbb{R}$ est la fonction objectif
* $g : \mathbb{R}^n \rightarrow \mathbb{R}^m$ représente les contraintes d’égalité

---

## Lagrangien

Le **Lagrangien** associé est défini par

$L(x,\lambda) = f(x) + \lambda^T g(x)$

où $\lambda$ est le **multiplicateur de Lagrange**.

Sous certaines conditions de régularité, la solution optimale $(x^*,\lambda^*)$ vérifie la propriété de **point selle** :

$L(x^*,\lambda) \leq L(x^*,\lambda^*) \leq L(x,\lambda^*)$

---

# Algorithme d’Uzawa

L’algorithme d’Uzawa est une méthode **primal-dual** exploitant la structure de point-selle du Lagrangien.

À chaque itération $k$, deux étapes sont réalisées.

## Étape primale

Minimisation du Lagrangien par rapport à $x$

$x^{k+1} = \arg\min_x L(x,\lambda^k)$

## Étape duale

Mise à jour du multiplicateur de Lagrange

$\lambda^{k+1} = \lambda^k + \tau , g(x^{k+1})$

où $\tau > 0$ est le **pas dual**.

---

## Condition de convergence

La convergence est garantie si le pas dual vérifie

$0 < \tau < \frac{2}{L}$

où $L$ est la constante de Lipschitz du gradient.

---

# Variante Arrow–Hurwicz

La méthode **Arrow–Hurwicz** remplace la minimisation exacte par une descente de gradient :

$x^{k+1} = x^k - \alpha \nabla_x L(x^k,\lambda^k)$

$\lambda^{k+1} = \lambda^k + \tau g(x^{k+1})$

Cette approche est plus simple par itération mais nécessite généralement **davantage d’itérations pour converger**.

---

# Problème test

Le problème utilisé pour les expérimentations est

minimiser

$f(x,y) = (x-0.5)^2 + (y-0.5)^2$

sous la contrainte

$x + y - 1 = 0$

La solution analytique est :

* $x^* = (0.5,0.5)$
* $\lambda^* = 1$
* $f(x^*) = 0$

---

# Méthodes implémentées

## Méthodes primales

Pour résoudre

$\min_x L(x,\lambda)$

les méthodes suivantes ont été testées :

* **Newton**
* **BFGS**
* **Descente de gradient à pas fixe**
* **Descente de gradient à pas variable**

Les lois de pas variable étudiées sont :

* décroissance linéaire : $\tau_k = \tau_0/(1+k)$
* décroissance quadratique : $\tau_k = \tau_0/(1+k^2)$
* décroissance exponentielle : $\tau_k = \tau_0 e^{-k}$

---

## Méthodes duales

Les mises à jour du multiplicateur ont été étudiées avec :

* gradient dual à pas fixe
* gradient dual à pas variable
* **Newton dual**
* **BFGS dual**

---

# Résultats principaux

## Comparaison des méthodes duales

| Méthode duale | Itérations | Erreur finale   |
| ------------- | ---------- | --------------- |
| Pas fixe      | 21         | 6.7e-07         |
| Linéaire      | 200        | non convergence |
| Quadratique   | 200        | non convergence |
| Exponentiel   | 200        | non convergence |
| Newton dual   | 3          | solution exacte |
| BFGS dual     | 3          | solution exacte |

Les méthodes **Newton dual** et **BFGS dual** atteignent la solution en seulement **3 itérations**.

---

## Influence de la méthode primale

Le choix de la méthode primale influence peu la convergence globale : toutes les méthodes convergent en environ **21–22 itérations**.

Cela confirme que la dynamique de l’algorithme est principalement contrôlée par la **mise à jour duale**.

---

## Sensibilité au pas dual

L’algorithme converge lorsque

$0 < \tau \leq 1$

et diverge pour des valeurs plus grandes.

La zone la plus stable se situe approximativement dans

$0.1 \leq \tau \leq 0.5$

---

# Comparaison Uzawa / Arrow–Hurwicz

* **Uzawa** : minimisation exacte → moins d’itérations
* **Arrow–Hurwicz** : itérations plus simples mais plus nombreuses

Uzawa apparaît donc **plus efficace en nombre d’itérations**.

---

# Conclusion

Cette étude met en évidence plusieurs points importants :

1. Les méthodes **Newton dual** et **BFGS dual** accélèrent fortement la convergence.
2. Le **pas dual** constitue le paramètre le plus critique.
3. Le choix de la méthode primale influence peu la convergence.
4. L’algorithme est **robuste vis-à-vis de l’initialisation**.
5. Uzawa converge plus rapidement qu’Arrow–Hurwicz en nombre d’itérations.

---

# Auteurs

Aya Malek Merabtine
Malek Kebbal



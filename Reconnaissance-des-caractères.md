# Reconnaissance de caractères
## L'algorithme de descente de gradient
C'est un algorithme permettant de trouver le `minimum` d’une fonction --> trouver l’estimateur du maximum de vraisemblance. 

Pour visualiser une fonction on imagine sa courbe. En tout point, si une dérivée est élevé la pente et pente. Si celle-ci est faible alors la pente est faible. Si elle vaut 0 alors c'est plat et on peut être au minimum.

> Rappels: On sait également que:
> * Dérivée positive => pente qui monte vers la droite => on va vers la gauche.
> * Dérivée négative => pente qui descend vers la droite => on va vers la droite.
> 
> Il y a 3 étapes: 
> 1. On prend un point au pif x0
> 2. On calcule la valeur de la pente f′(x0)
> 3. On avance dans la direction opposée à la pente : x1=x0−α∗f′(x0)
> Ici, α correspond à ce fameux taux d’apprentissage, et le moins permet d’aller dans la direction opposée.

_Attention au taux d'apprentissage:_
_+ la valeur α est grande, plus on va avancer vite, mais l’algorithme risque de ne jamais converger._
_+ la valeur α est petite, plus on va avancer lentement, et donc plus ça va être long de converger._

2 problèmes très récurrents en Deep Learning:
* ### Exploding gradient: 
     taux d’apprentissage trop élevé = instabilité de l’algorithme à cause d'un gros réseau. Les gradients de chaque couche sont multiplié entre eux d'où une explosion exponentielle.
* ### Vanishing gradient: 
     inverse, le gradient est trop petit 

Sur un algorithme de Machine Learning: régression logistique
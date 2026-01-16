# Exercice 2

## Partie 1 (méthode choisie `withdrawMoney()`)

La complexité cyclomatique est de 5.

## Partie 2

Le problème dans cette fonction est que le if est beaucoup trop chargé. Il faudrait extraire toute la logique de validation dans une autre fonction qu'on pourrait nommé par exemple `canWithdraw()`. La méthode prendra en paramètre le montant et retourne un booléen.

## Partie 3 (Bonus)

Après le refactoring, avec `CK-metrics` la complexité cyclomatique est passé à 2.

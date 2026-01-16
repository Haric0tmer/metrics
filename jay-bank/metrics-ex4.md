# Exercice 4

## Premier problème

Local variables should not be declared and then immediately returned or thrown (java:S1488)

Person.java:236

Cette erreur cause un problème de lisibilité car cela ajoute de la complexité au code. Cela va rendre la maintenant plus difficile dans le futur. Au lieu de déclarer la variable pour la retournere juste après il vaut mieux directement retourner le contenu de la variable.

## Deuxième problème

String literals should not be duplicated (java:S1192)

BankAccountApp.java:92

Ici une utilise la constante "BALANCE" à plusieurs reprises. Ceci pose un problème pour la maintenabilité car si cette variable doit changer un jour il faudrait aller retrouver dans le code où cette variable est appelée a chaque fois. Il faut ici déclarer une constante que l'on réutilise.

## Troisième problème

Try-with-resources should be used (java:S2093)

BankAccount.java:185

Le problème ici concerne la mémoire et le garbage collector de java. Avec cette syntaxe de try, nous n'avons pas la sureté que les ressources seront récupérées par le garbage collector. Si on utilise la syntaxe du try-with-ressources inctroduite avec java 7, nous serons sur que les ressources seront libérées une fois utilisées : 

```java
try (InputStream input = Files.newInputStream(path)) {
  // "input" will be closed after the execution of this block
}
```

## Problème résolu

N°1 et N°2

## Corrélation

En reprenant le tableau de l'ex 3 on a :

| Class | LOC | WMC | CBO | LCOM | NB issue sonar |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bank** | 413 | 14 | 3 | 0 | 19 |
| **BankAccount** | 495 | 21 | 2 | 46 | 16 |
| **Person** | 325 | 23 | 0 | 79 | 8 |

Je ne remarque pas forcement de corrélation entre la valeur de WMC/CBO et le nb d'issue sonarcube reportées. En effet la classe avec le plus grand WMC (23) contient 8 issue sonar. Et la classe se trouvant juste derrière avec seulement 2 méthodes en moins en contient le double, 16. 
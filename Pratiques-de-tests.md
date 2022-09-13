Voici les pratiques de test définies et appliquées par l'équipe.

# Pyramide de tests
L'équipe souhaite respecter le concept de pyramide de tests, selon lequel plus on monte dans la pyramide, moins les tests sont nombreux et plus ils couvrent de code (pris individuellement).
```
                /\
               /  \
              /    \
             /  e2e \
            /--------\
           /   integ  \
          /------------\
         /     unit     \
        /________________\
```

# Tests unitaires
L'équipe encourage fortement le TDD (développement piloté par les tests). Ainsi, les tests unitaires devraient être nombreux et couvrir une proportion importante du code. Tout ce qui peut être testé doit l'être.

# Tests d'intégration
Pour l'instant, aucun test d'intégration n'est prévu par l'équipe. Cela sera peut-être appelé à changer au cours du projet.

# Tests end to end
Les tests de bout en bout (end to end) conçus par l'équipe font des appels HTTP au serveur. On teste chaque route (endpoint), mais on ne teste pour chacune que le _happy path_, le cas de réussite. On ne fait ainsi pas de requêtes invalides pour tester les messages d'erreurs retournés.

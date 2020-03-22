# Audit de qualité du code & performance de l'application

Dans cette partie nous allons comparer l'application initiale (au début de reprise du projet) et l'[application améliorée](https://github.com/thomas-claireau/PHP-P8-Openclassrooms/wiki/Am%C3%A9lioration-du-projet)

## Audit de qualité du code

Plusieurs outils ont été utilisés pour tester la qualité du code. Nous allons présenter des analyses de code réalisées sur Codacy et CodeClimate. Nous avons aussi mis en place des tests unitaires et fonctionnels pour vérifier la qualité du code mais aussi détecter les bugs et dépréciations.

### Codacy & CodeClimate

Les analyses Codacy et CodeClimate n'ont pas révélés de problèmes majeurs sur le code de l'application. Néanmoins, des erreurs de sécurités ont été relevés sur la version initiale de l'application. Parmis les plus problématiques, nous retrouvons l'utilisation de variable superglobale sans filtre php particulier (\$\_SERVER) ainsi que l'affichage de code HTML via la méthode php `echo`, ce qui est déconseillé.

L'analyse des deux projets (initial et amélioré) sont disponibles en suivant les liens suivants : [projet initial](https://app.codacy.com/manual/thomas-claireau/PHP-P8-initial/dashboard) / [projet amélioré](https://app.codacy.com/manual/thomas-claireau/PHP-P8-Openclassrooms/dashboard)

### PHPUnit

Concernant PHPUnit, 61 tests ont été réalisés pour un rapport de couverture de l'application supérieur à 85%. Le rapport de tests est [disponible ici](http://phpunit.todoandco.thomas-claireau.fr/).

### Conclusion

L'audit de qualité de code des deux projets (initial et amélioré) nous as permis d'observer que la montée de version a eu des bénéfices en terme de qualité de code mais aussi de sécurité. Ce n'est pas pour autant que le projet initial n'était pas sécurisé, mais la version de Symfony 3.1 n'était plus supporté et des failles de sécurité commencaient à apparaitre, comme nous l'a rappelé GitHub lors de l'installation du projet :

<img src="./images/erreur-securite.PNG" style="width: 50%">

Dans le même temps, qui dit montée de version Symfony, dit aussi montée de version PHP. Nous sommes passé de la 5.4 à la 7.2, ce qui nous as permis d'éliminer bon nombre de méthode PHP dépréciées.

## Audit de performance de l'application

### Blackfire

### Chrome Dev Tools

### Conclusions

Blackfire (comparaison avant / après) + minimum 5 tests par page pour plus de précision (en localhost)

Google Dev Tools (comparaison avant / après) + minimum 5 tests par page pour plus de précision (en localhost)

A la suite de l'audit de performance et de qualité du code, tirez les conclusions :

-   Parler de ce qui a déja été fait et mettre en lumière les comparaisons
-   Parler de ce qui pourrait être fait par la suite

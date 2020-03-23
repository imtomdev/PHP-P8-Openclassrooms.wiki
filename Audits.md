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

Nous allons présenter dans cette partie un comparatif de performance entre l'application initiale et l'application améliorée.

Pour les deux outils utilisés (BlackFire, Chrome Dev Tools), nous faisons 1 test de performance par application sur les pages centrales de l'application (login / accueil / liste utilisateurs / liste de tâches).

Après chaque test de performance, chaque application est rechargée entièrement, y compris le cache de l'application (via un `php bin/console cache:clear`).

Bonus : relevés de performance avec l'outil "Audit" de Google Dev Tools

Pour compléter nos données, nous avons aussi effectué un test sur chaque application avec l'outil d'Audits de Chrome dev tools.

Grâce à ces données, nous allons pouvoir allez plus loin dans notre audit afin d'optimiser notre application.

Cet outil nous permet de réaliser un test encore plus fiable sur chaque application car il simule la même connexion entre les tests.

Paramètres lors des tests (BlackFire puis Chrome dev tools) :

Nous testons les applications en local, elles ne sont pas hébergées en ligne. Nous avons donc adaptés les paramètres au niveau de la console Google pour simuler une connexion identique entre les tests :

Throttling : Connexion 4G normale

<img src="./images/audits/throtling-chrome.JPG" style="width: 50%">

### Blackfire + Profiler Symfony

Dans cet audit de performance, nous allons utilisé BlackFire pour relever le temps de chargement et le pic d'utilisation de la mémoire vive nécessaire pour charger la page demandée.

Malheureusement, nous ne pouvons pas avoir accès à d'autres métriques avec un plan gratuit. Nous allons donc compléter cet audit avec les informations du profiler Symfony. Plus précisément, nous allons relever le nombre d'appels à la base de données ainsi que le temps d'éxécution des requêtes SQL.

Résultats des relevés de performance

Ajout comparaison blackfire entre applications

| Application initiale   | Chargement ressources (s) | Mémoire consommée (mb) | Nombre requêtes SQL | Temps exécution SQL (s) |
| ---------------------- | ------------------------- | ---------------------- | ------------------- | ----------------------- |
| Accueil (déconnecté)   | 0.494                     | 11.9                   | 0                   | 0                       |
| Accueil (connecté)     | 0.822                     | 14.8                   | 1                   | 0.059                   |
| Liste des tâches       | 0.889                     | 14.9                   | 2                   | 0.103                   |
| Liste des utilisateurs | 0.939                     | 14.8                   | 2                   | 0.104                   |

<img src="./images/audits/blackfire-application-initiale.JPG" style="width: 50%; margin: 20px 0">

| Application améliorée  | Chargement ressources (s) | Mémoire consommée (mb) | Nombre requêtes SQL | Temps exécution SQL (s) |
| ---------------------- | ------------------------- | ---------------------- | ------------------- | ----------------------- |
| Accueil (déconnecté)   | 0.608                     | 17.5                   | 0                   | 0                       |
| Accueil (connecté)     | 0.953                     | 20.2                   | 3                   | 0.155                   |
| Liste des tâches       | 1.24                      | 21.9                   | 3                   | 0.186                   |
| Liste des utilisateurs | 1.07                      | 21.8                   | 2                   | 0.197                   |

<img src="./images/audits/blackfire-application-amelioree.JPG" style="width: 50%; margin: 20px 0">

### Chrome Dev Tools

Résultats des relevés de performance

| Application initiale      | Accueil (connecté) | Liste des tâches | Liste des utilisateurs |
| ------------------------- | ------------------ | ---------------- | ---------------------- |
| Nombre de requête         | 9                  | 10               | 7                      |
| Ressources externes (mb)  | 335                | 305              | 218                    |
| Poids des ressources (mb) | 334                | 303              | 216                    |
| Chargement total (s)      | 5.04               | 4.89             | 4.23                   |
| Chargement du DOM (s)     | 3.14               | 2.97             | 3.36                   |
| Chargement de la page (s) | 3.57               | 3.32             | 3.79                   |

| Application améliorée     | Accueil (connecté) | Liste des tâches | Liste des utilisateurs |
| ------------------------- | ------------------ | ---------------- | ---------------------- |
| Nombre de requête         | 16                 | 16               | 14                     |
| Ressources externes (mb)  | 0.780              | 481              | 401                    |
| Poids des ressources (mb) | 1.6                | 1.3              | 1.3                    |
| Chargement total (s)      | 3.75               | 3.86             | 3.86                   |
| Chargement du DOM (s)     | 2.4                | 2.95             | 2.96                   |
| Chargement de la page (s) | 2.54               | 3.17             | 3.14                   |

### Conclusions

Blackfire (comparaison avant / après)

Google Dev Tools (comparaison avant / après)

A la suite de l'audit de performance et de qualité du code, tirez les conclusions :

-   Parler de ce qui a déja été fait et mettre en lumière les comparaisons
-   Parler de ce qui pourrait être fait par la suite

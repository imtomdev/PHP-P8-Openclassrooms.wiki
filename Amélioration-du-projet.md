# Amélioration du projet

Des améliorations ont été apportées au projet initial.

## Correction d'anomalies

### Une tâche doit être rattaché à un utilisateur

Initialement, lors de la création d'une tâche, cette dernière n'était pas rattaché à un utilisateur.

Nous avons donc modifier le projet pour introduire une relation ManyToOne entre les tâches et les utilisateurs. Pour réaliser cela il a fallu modifier l'entité Task pour introduire cette nouvelle relation. De cette manière, chaque tâche est relié à un utilisateur.

Les tâches déja créés sont, elles, rattachées à un utilisateur anonyme qui existe en base de données. Des vérifications sont appliquées dans le code pour lier l'utilisateur anonyme avec les tâches qui n'ont pas d'utilisateur.

Enfin, a la modification d'une tâche, il n'est pas possible de changer l'utilisateur qui a initialement créé la tâche.

### Ajout / edition user : choix d'un role admin / user

Par défaut, il n'y avais pas de gestion des rôles entre les utilisateurs sur le projet.

Pour corriger cela, nous avons implémenté deux rôles ROLE_ADMIN et ROLE_USER pour gérer les utilisateurs de l'application.

A la création d'un nouvel utilisateur, il est automatiquement demandé de choisir entre le role administrateur et le role utilisateur. A l'édition d'un utilisateur, il est aussi possible de changer le rôle de ce dernier.

Pour rappel, seulement les administrateurs peuvent avoir accès à l'administration des utilisateurs.

### Montée de version majeure de Symfony

La 3ème et dernière anomalie que nous avons corrigée est l'erreur de sécurité remontée par GitHub concernant la version de Symfony, initialement utilisée sur ce projet (3.1).

Comme le montre la capture suivante, nous étions confronté à une erreur de sécurité critique, qui exposait notre projet à des dangers.

<img src="./images/erreur-securite.PNG" style="width: 50%">

Nous avons donc décidé d'effectuer une montée de version majeure de Symfony pour passer de la version 3.1 à 4.2, une des dernières versions LTS (Long Time Support). Nous n'avons pas voulu passer sur Symfony 5 car cette version n'est pas LTS et peut donc contenir des bugs.

Indirectement, nous avons du aussi réaliser une montée de version de PHP pour passer de la 5.4 à la 7.2.

## Nouvelles fonctionnalités

### Gestion des autorisations par rapport aux roles

-   Seuls les utilisateurs ayant le role admin peuvent accéder aux pages de gestions des utilisateurs
-   Les tâches ne peuvent être supprimées que par les utilisateurs ayant créer les tâches en question
-   Les tâches rattachés à l'utilisateur anonyme peuvent être supprimé uniquement par les utilisateurs ayant le rôle administrateur
-   Mise en place des voters symfony pour controler les droits

### Implémentation de tests automatisés

-   PHP unit : tests unitaires et fonctionnel de l'application (entité + controlleur)
-   Rapport de couvertures du code > 80%
-   Utilisation des fixtures pour générer des données de tests

### Ajout d'une documentation du code -> PHPDoc

Ajout d'une documentation du code -> PHPDoc

### Amélioration du code

-   Suite à la montée de version en 4.2 de Symfony, le code s'est amélioré (voir audits)
-   Changement de la classe qui est étendu au niveau des controllers : AbstractController
-   Injection des bundles Symfony en autowiring
-   Injection des dépendances dans les paramètres des méthodes ou dans le constructeur
-   Amélioration de l'authentification : suppression des méthodes loginCheck et logoutCheck, remplacées par une méthode login et une méthode logout renvoyant une exception
-   PHPDoc

## Refacto design

### Formulaires

-   Formulaires

### Vue liste des tâches

-   Vue liste des tâches

### Mise en place de Webpack Encore

-   Mise en place de Webpack Encore (gestion plus rapides des assets -> performance)

## Ce qui peut être mis en place

Ce qu'il peut être mis en place par la suite :

### Intégration continue

-   Mettre en place l'intégration continue sur le projet (Travis Yml, Gitlab CI...)

### Symfony Insight

-   Profiter d'un abonnement Symfony Insight pour améliorer le projet

### Repenser entièrement le design

-   Revoir tout le design en s'inspirant d'exemple de site concurent comme todoMVC

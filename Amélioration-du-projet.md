# Amélioration du projet

## Correction d'anomalies

### Une tâche doit être rattaché à un utilisateur

-   sauvegarde de la tâche -> user rattaché a une tache (rattaché l'utilisateur authentifié)
-   modification d'une tâche -> pas possible de changer l'utilisateur
-   tâches déja créées -> rattaché a un utilisateur anonyme

### Ajout / edition user : choix d'un role admin / user

-   Ajout / edition user : choix d'un role admin / user

### Montée de version majeure de Symfony

-   Symfony 3.1 -> 4.2 (derniere version LTS) + montrer image erreur de sécurité github + Indirectement, cela implique aussi une montée de version de PHP : 5.4 vers 7.2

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

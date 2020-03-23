# Documentation : comment fonctionne l'authentification ?

## Construction de l'entité User

-   Construction par la console -> make:user
-   Implémentation de la UserInterface = méthodes obligatoire

## Configurer le composant Security de Symfony (security.yaml)

### Security.yaml - Le provider

Partie provider : permet d'indiquer à Symfony l'objet User utilisé pour l'authentification. Permet aussi de recharger l'utilisateur en cas de mauvais mot de passe par ex (système de session). Il est nécessaire dans la configuration d'indiquer au provider où aller chercher les informations utilisateurs :

-   users_in_memory : dans la mémoire : les identifiants sont rentrés directement dans le fichier security
-   entity : choix d'une entité : le système va chercher en base de données

### Security.yaml - L'encoder

-   Partie encoder
    -   Ajouter l'entité user
        -   Choisir un algo pour les crypter les mdp
        -   Choisir un cout (attention aux couts élevés -> perf)

### Security.yaml - Le firewall

-   Partie firewall : le système d'authentification défini par Symfony.
    -   dev : défini via une regex (patttern) les sources ignorés par le pare feu de symfony. La clé security passé à false permet de laisser l'accès à ses ressources en "desactivant" le pare feu.
    -   main : définit le comportement du pare feu pour tous le site (donc pas de pattern ici pour correspondre à toutes les urls)
        -   anonymous : précise que le pare feu doit être accessible de manière anonyme
        -   pattern : toutes les urls sont concernés. On verra par la suite comment ignorer des urls spécifiques (access_control)
    -   le fournisseur d'authentification : on configure ici la manière de s'authentifier. Il en existe plusieurs que vous pouvez [consulter ici](https://symfony.com/doc/4.2/security/auth_providers.html).
        -   Dans notre cas nous avons choisi l'utilisation d'un formulaire d'authentification (form_login).
            -   check_path : définit la route Symfony utilisé pour l'authentification. De cette manière, le pare-feu laissera entrer cette route pour afficher le formulaire de connexion.
            -   UserType.php + UserController.php : construction du formulaire de connexion
                -   UserType : construction du formulaire à l'aide du builder symfony
                -   création du formulaire sur la page à l'aide de la méthode createForm() -> affichage du formulaire sur la route associée (/login)
        -   logout > path : définit la route utilisé pour déconnecter un utilisateur. Ajout dans le controller user d'une route pour la déconnexion - df
            -   logout > target : définit vers quel route rediriger l'utilisateur déconnecté (cette route devra être créer au préalable dans un controlleur)

### Security.yaml - Access control

-   Access control : permet d'autoriser des accès à certaines ressources / pages en fonction du rôle de l'utilisateur connecté (ROLE_USER, ROLE_ADMIN...).
    -   path : définit le chemin d'accès à la page
    -   roles : quel(s) rôle(s) ont accès à cette page

## Mise en place des Voters de Symfony

-   Voter : L'utilisateur d'access_control est conseillé dans la plupart des cas, mais si nous voulons une gestion plus poussé des rôles dans notre application (ce qui est notre cas), nous devons utiliser le système de Voter Symfony. Un voter permet d'autoriser un utilisateur à effectuer une action particulière (ajouter une tâche, voir la liste des utilisateurs etc...)

    -   Pour ajouter un voter, vous pouvez passer par le terminal : make:voter
    -   Exemple : accès à la gestion des utilisateurs : UserVoter
        -   supports() : vérifie que le "sujet" passé en paramètre est bien une instance de la classe User
        -   voteOnAttribute() : en fonction de l'attribut utilisé, on vérifié que l'utilisateur peut faire telle ou telle chose
            -   On renseigne un attribut sous forme d'une constante PHP associée à une classe. Ex : VIEW -> canView() -> on ajoute ensuite notre propre logique dans la méthode canView pour définir quel utilisateur pourra réaliser cette action.
            -   Utilisation du Voter dans un controller symfony
                -   Instanciation de l'interface "AuthorizationCheckerInterface" pour nous permettre d'utiliser la méthode "isGranted" pour vérifier que l'utilisateur connecté a bien le bon rôle pour effectuer l'action. 2 paramètres pour isGranted : la constante PHP défini dans le Voter (ex : VIEW) puis l'utilisateur actuellement connecté. La méthode renverra true si l'utilisateur est autorisé et false dans le cas contraire.

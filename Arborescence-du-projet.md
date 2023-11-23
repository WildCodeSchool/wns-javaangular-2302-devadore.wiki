Angular -> client-side
+---app : Fichiers du composant racine (html, scss, ts), servant de point d'entrée pour l'application.
|   |   app-routing.module.ts
|   |   app.component.html
|   |   app.component.scss
|   |   app.component.ts
|   |   app.module.ts
|   |   
|   +---auth : Contient les composants et services liés à l'authentification (login, enregistrement, réinitialisation du mot de passe).
|   |   |   auth-routing.module.ts : Définit les routes pour l'application, en mappant les URL vers les composants.
|   |   |   auth.component.html
|   |   |   auth.component.scss
|   |   |   auth.component.ts
|   |   |   auth.interceptor.ts : Intercepteur HTTP pour ajouter le jeton d'authentification aux requêtes sortantes.
|   |   |   auth.module.ts : Module Angular pour regrouper tous les composants et services liés
|   |   |   
|   |   +---forgot-password
|   |   |       forgot-password.component.html
|   |   |       forgot-password.component.scss
|   |   |       forgot-password.component.ts
|   |   |       
|   |   +---login
|   |   |       login.component.html
|   |   |       login.component.scss
|   |   |       login.component.ts
|   |   |       
|   |   +---register
|   |   |       register.component.html
|   |   |       register.component.scss
|   |   |       register.component.ts
|   |   |       
|   |   \---reset-password
|   |           reset-password.component.html
|   |           reset-password.component.scss
|   |           reset-password.component.ts
|   |           
|   +---models : Définit les modèles de données (comme user.model.ts, quiz.model.ts), utilisés pour typer les données dans l'application.
|   |       answer.model.ts
|   |       category.model.ts
|   |       create-quiz.model.ts
|   |       question.model.ts
|   |       quiz.model.ts
|   |       role.model.ts
|   |       user-image.ts
|   |       user.model.ts
|   |       
|   +---pages : Contient les composants représentant les pages de l'application (comme home, quiz, user).
|   |   +---error-rediction
|   |   |   +---error
|   |   |   |       error.component.html
|   |   |   |       error.component.scss
|   |   |   |       error.component.ts
|   |   |   |       
|   |   |   \---unauthorized
|   |   |           unauthorized.component.html
|   |   |           unauthorized.component.scss
|   |   |           unauthorized.component.ts
|   |   |           
|   |   +---home
|   |   |       home.component.html
|   |   |       home.component.scss
|   |   |       home.component.ts
|   |   |       
|   |   +---quiz
|   |   |   |   quiz-routing.module.ts
|   |   |   |   quiz.module.ts
|   |   |   |   
|   |   |   \---components
|   |   |       +---quiz-create
|   |   |       |       quiz-create.component.html
|   |   |       |       quiz-create.component.scss
|   |   |       |       quiz-create.component.ts
|   |   |       |       
|   |   |       +---quiz-edit
|   |   |       |       quiz-edit.component.html
|   |   |       |       quiz-edit.component.scss
|   |   |       |       quiz-edit.component.ts
|   |   |       |       
|   |   |       +---quiz-list-user
|   |   |       |       quiz-list-user.component.html
|   |   |       |       quiz-list-user.component.scss
|   |   |       |       quiz-list-user.component.ts
|   |   |       |       
|   |   |       +---quiz-play
|   |   |       |       quiz-play.component.html
|   |   |       |       quiz-play.component.scss
|   |   |       |       quiz-play.component.ts
|   |   |       |       
|   |   |       \---quiz-preview
|   |   |               quiz-preview.component.html
|   |   |               quiz-preview.component.scss
|   |   |               quiz-preview.component.ts
|   |   |               
|   |   \---user
|   |       |   user-routing.module.ts
|   |       |   user.component.html
|   |       |   user.component.scss
|   |       |   user.component.ts
|   |       |   user.module.ts
|   |       |   
|   |       +---user-detail
|   |       |       user-detail.component.html
|   |       |       user-detail.component.scss
|   |       |       user-detail.component.ts
|   |       |       
|   |       \---user-list
|   |               user-list.component.html
|   |               user-list.component.scss
|   |               user-list.component.ts
|   |               
|   +---services : Contient les services Angular qui gèrent la logique métier (comme auth.service.ts, quiz.service.ts).
|   |       answer.service.ts
|   |       auth.guard.ts
|   |       auth.service.ts
|   |       category.service.ts
|   |       create.quiz.guard.ts
|   |       edit.quiz.guard.ts
|   |       header-util.service.ts
|   |       image.service.ts
|   |       question.service.ts
|   |       quiz.service.ts
|   |       role.service.ts
|   |       toastService.ts
|   |       user-profile-service.ts
|   |       user.owns.profile.guard.ts
|   |       user.service.ts
|   |       
|   +---shared : Contient des modules, composants ou services partagés dans toute l'application.
|   |   |   shared.module.ts
|   |   |   
|   |   +---logo
|   |   |       logo.component.html
|   |   |       logo.component.scss
|   |   |       logo.component.ts
|   |   |       
|   |   \---toast
|   |           toast.component.html
|   |           toast.component.scss
|   |           toast.component.ts
|   |           
|   \---validators
|           email.validator.ts
|           number.validator.ts
|           password.validator.ts
|           question.validator.ts
|           
+---assets : Contient les ressources statiques comme les images et les fichiers de style.
|   |   .gitkeep
|   |   
|   \---images
|       \---defaultAvatars
|               Quiz4All.png
|               wizard.png
|               
\---environments : Contient les fichiers de configuration pour différents environnements (développement, production).
        environment.preprod.ts
        environment.prod.ts
        environment.ts

A la racine ->        
angular.json : Fichier de configuration pour les projets Angular CLI, spécifiant les paramètres du projet et les options de build.
Dockerfile : Instructions pour Docker pour construire une image de conteneur pour l'application.
karma.conf.js : Fichier de configuration pour Karma, un exécuteur de tests pour JavaScript.
package.json : Contient les métadonnées du projet, y compris les dépendances et les scripts.
tailwind.config.js : Fichier de configuration pour Tailwind CSS, un framework CSS basé sur des utilitaires.
tsconfig.app.json : Configuration TypeScript pour l'application Angular.
tsconfig.json : Fichier de configuration TypeScript principal, définissant les options du compilateur pour le projet.

***

Spring -> server-side
+---java
|   \---com
|       \---wcs
|           \---server
|               |   ServerApplication.java : Fichier principal de l'application Spring Boot, point d'entrée pour démarrer l'application.
|               |   
|               +---configuration
|               |       ApplicationConfig.java : Configuration générale de l'application Spring.
|               |       WebConfig.java : Configuration spécifique au web, comme la résolution de vues ou les intercepteurs.
|               |       
|               +---controller : Contrôleurs qui gèrent les requêtes HTTP, agissant comme une interface entre les services Spring et les requêtes clients.
|               |   |   AnswerController.java
|               |   |   CategoryController.java
|               |   |   ImageController.java
|               |   |   QuestionController.java
|               |   |   QuizController.java
|               |   |   UserController.java
|               |   |   
|               |   \---auth
|               |           AuthController.java : Gère l'authentification.
|               |           RegistrationController.java : Contrôle l'enregistrement des utilisateurs.
|               |           
|               +---dto (Data Transfer Objects) : Objets utilisés pour transférer les données entre les couches de l'application entre les contrôleurs et les services.
|               |       AnswerDTO.java
|               |       CategoryDTO.java
|               |       CreateQuizDTO.java
|               |       ImageDTO.java
|               |       QuestionDTO.java
|               |       QuizDTO.java
|               |       ResetPasswordRequestDTO.java
|               |       RoleDTO.java
|               |       SimpleUserDTO.java
|               |       UpdateQuizDTO.java
|               |       UserDTO.java
|               |       
|               +---entity (Classes) : Représentent les entités dans la base de données, utilisées avec JPA (Java Persistence API).
|               |       Answer.java
|               |       Category.java
|               |       Image.java
|               |       Question.java
|               |       Quiz.java
|               |       QuizAttempt.java
|               |       Role.java
|               |       User.java
|               |       UserLoginRequest.java
|               |       UserRegistrationRequest.java
|               |       
|               +---errormessage (Classes) : Personnalisent les messages d'erreur et la gestion des exceptions.
|               |       EmailAlreadyTakenException.java
|               |       ResourceNotFoundException.java
|               |       UnauthorizedException.java
|               |       UsernameAlreadyTakenException.java
|               |       
|               +---repository (Interfaces) : Utilisées pour l'accès aux données, souvent en étendant JpaRepository pour bénéficier des opérations CRUD.
|               |       AnswerRepository.java
|               |       CategoryRepository.java
|               |       ImageRepository.java
|               |       QuestionRepository.java
|               |       QuizRepository.java
|               |       RoleRepository.java
|               |       UserRepository.java
|               |       
|               +---security : Classes et configurations relatives à la sécurité. Gèrent l'authentification, l'autorisation et d'autres aspects de la sécurité.
|               |       CustomAuthenticationProvider.java : Implémente la logique personnalisée d'authentification.
|               |       GlobalExceptionHandler.java : Gère les exceptions à l'échelle de l'application.
|               |       JwtAuthenticationFilter.java : Filtre les requêtes pour vérifier les JWT (JSON Web Tokens).
|               |       JwtResponse.java : Modélise la réponse contenant le JWT après authentification.
|               |       JwtTokenProvider.java : Génère, valide et gère l'expiration des JWT.
|               |       SecurityConfig.java : Configure les règles de sécurité de l'application.
|               |       SwaggerConfig.java : Configure Swagger pour la documentation de l'API.
|               |       TokenRefreshRequest.java : Modèle pour les demandes de rafraîchissement de token JWT.
|               |       
|               +---service (Classes) : Contiennent la logique métier et interagissent avec les couches de données.
|               |       AnswerService.java
|               |       CategoryService.java
|               |       CustomUserDetailsService.java
|               |       EmailService.java
|               |       ImageService.java
|               |       QuestionService.java
|               |       QuizService.java
|               |       RoleService.java
|               |       UserService.java
|               |       
|               \---utils
|                       ImageCompressionUtils.java
|                       
\---resources
    |   application.properties : Fichier de configuration pour l'application Spring, contenant des paramètres comme la configuration de la base de données.
    |   
    +---db
    |   \---migration : Scripts SQL pour la migration de la base de données via des outils comme Flyway.
    |           V1__Initial.sql
    |           V2__insertData.sql
    |           
    \---templates : Template pour les emails, par exemple pour la réinitialisation des mots de passe.
            resetPasswordEmail.html
            

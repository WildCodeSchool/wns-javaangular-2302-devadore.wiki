Fonctionnement : 

Contrairement à une requête HTTP qui se ferme après la réponse du serveur au client, une requête Websocket permet une connexion bidirectionnelle en temps réel. C’est à dire qu’une fois que la connexion est établie avec le serveur, elle reste ouverte. Plusieurs clients peuvent donc se connecter au serveur avec une connexion Websocket et pourront donc recevoir en temps réel des mises à jours. A la connexion, le code de requête HTTP est [101](https://developer.mozilla.org/fr/docs/Web/HTTP/Status/101?utm_source=mozilla&utm_medium=devtools-netmonitor&utm_campaign=default) pour ‘*Switching Protocol*’.

Dans le cas de Quiz4All on passera par le framework [Atmosphere](https://www.async-io.org/) ([Repo Github](https://github.com/Atmosphere/atmosphere)) en version 3.0.3. On aurait pu utiliser la dependance spring websocket mais Atmosphere semble plus complet, il est très flexible et compatible avec de nombreux serveurs et conteneur Web. Une des grosses caractéristiques est le Fall-Back automatique qui permet dans le cas ou le websocket n’est pas disponible de basculer sur d’autres technologies alternatives automatiquement. L’inconvenient de l’utiliser est que la courbe d’apprentissage est plus longue que pour Spring-Websocket. 

Coté back on a un fichier de configuration WebSocketConfig afin d’y ajouter des Beans et configuer la route d’accès au websocket (/websocket/*). On a aussi accès à certaines méthodes de configuration du websocket.

L’autre fichier est RoomWebSocketHandler, on y ajoute le path (/websocket/room), cette route se basera donc sur le fichier de conf WebSocketConfig et contiendra en général 3 méthodes surchargées. 
 - L’une pour le handshake, c’est à dire l’initialisation de la connexion Websocket (donc une requête HTTP 101) 
 - Une pour la fermeture de la connexion 
 - Et une autre qui recevera des messages au format JSON venant du front. Par exemple, le front pourrait envoyé un message de type `{ "message" : "create" }` et on pourrait écrire une logique se basant sur ce JSON (Si le message contient “create” alors….).

Configuration : <br>
Un fichier de config coté back (WebSocketConfig.java).

![configwebsocket](https://github.com/WildCodeSchool/wns-javaangular-2302-devadore/assets/90612769/5fac23e4-1e80-4644-8573-1e5d7d719657)

On y déclare de nouveaux beans.
- La méthode atmosphereServlet retourne simplement une instance de AtmosphereServlet. C’est notre point d’entrer pour gérer les requêtes Websocket.
- La méthode atmosphereServletRegistration permet d’enregistrer un nouveau servlet. Dans le contexte d’une application SpringBoot toutes les requêtes http passent par le DispatcherServlet et les redirige vers nos controller. Le but ici est de traiter les requêtes Websocket vers le servlet Atmosphere. On déclare donc un chemin ou toutes les requêtes commençant par “/websocket/” seront traité par astmosphereServlet et non par le DispatcherServlet 
Puis on configure le servlet pour qu’Atmosphere sache où chercher les composants essentiels à son fonctionnement et dans quel package il doit scruter les classes. On fait en sorte que le servlet soit prêt à l’emploi directement au chargement de l’app et qu’il prenne en charge les requêtes asynchrones. (lignes 21, 22, 23)
- La méthode atmosphereFramework retourne le framework associé au servlet, permettant un accès plus facile pour d'autres configurations ou utilisations dans l'application.
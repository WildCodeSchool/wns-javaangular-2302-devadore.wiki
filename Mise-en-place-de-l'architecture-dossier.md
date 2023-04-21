Welcome to the wns-javaangular-2302-devadore wiki!

................#  sinon ça crache ❌

* Pour lancer le projet "starter" (4/21/203) il faut dans le fichier "application .properties" faire pointer la base de donnée sur un schéma (par ex. quizz4all) et une table (par ex. user) et entrer vos valeurs personnelles (name + pswd).

***

* ici j'ai utiliser un schéma perso (users) et pointé sur une table user(`id`, `firstname`, `lastname`, `email`).
 
`spring.datasource.url=jdbc:mysql://localhost:3306/users?serverTimezone=GMT
spring.datasource.username=perso
spring.datasource.password=perso
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect`

*** 
créer une liste de user pour avoir du contenu à afficher :

INSERT INTO `user` (`firstname`, `lastname`, `birthdate`, `email`, `password`, `avatar`, `role_id`, `quiz-room_id`, `quiz_id`, `score`)
VALUES
    ('John', 'Doe', '1990-05-21 00:00:00', 'johndoe@gmail.com', 'password123', 'https://example.com/avatar1.jpg', 1, 1, 1, 954),
    ('Jane', 'Smith', '1995-09-12 00:00:00', 'janesmith@yahoo.com', 'password456', 'https://example.com/avatar2.jpg', 2, 2, 2, 978),
    ('Michael', 'Johnson', '1987-11-02 00:00:00', 'michaeljohnson@hotmail.com', 'password789', 'https://example.com/avatar3.jpg', 1, 1, 2, 1045),
    ('Emily', 'Brown', '2000-03-15 00:00:00', 'emilybrown@gmail.com', 'passwordabc', 'https://example.com/avatar4.jpg', 2, 2, 1, 1112);

🚨 si ça ne fonctionne pas, faire son propre petit schéma users + table user(`id`, `firstname`, `lastname`, `email`) dans son coin ....en attendant !

***
***

* rebuild le projet et le toutime
* run le bonzin (spring + angular)



Welcome to the wns-javaangular-2302-devadore wiki!




* Pour lancer le projet "starter" il faut dans le fichier "application .properties" faire pointer la base de donnée sur un schéma et entrer vos valeurs personnelles (name + pswd).

***

* ici j'ai utiliser un schéma `quizzforall` 
 
`spring.datasource.url=jdbc:mysql://localhost:3306/quizzforall?serverTimezone=GMT`
`spring.datasource.username=lateam`
`spring.datasource.password=devAdore`
`spring.jpa.show-sql=true`
`spring.jpa.hibernate.ddl-auto=update`
`spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect`

![UML_DB](https://github.com/WildCodeSchool/wns-javaangular-2302-devadore/blob/basic_architect-security-refactor/server/src/main/resources/database/script.sql)
***
> Le schéma se trouve => server/src/main/resources/database/script.sql
***

*** 
> Les INSERT INTO provisoires pour la base de donnée se trouvent => server/src/main/resources/database/insert.sql
***

* rebuild le projet et le toutime
* run le bonzin (spring + angular)


***
> Résultat attendu 👍 
![image](https://user-images.githubusercontent.com/102355464/233784903-3e2f6bd1-e92c-4cae-b40a-fd6f679f68c9.png)



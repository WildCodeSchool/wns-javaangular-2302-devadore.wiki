Welcome to the wns-javaangular-2302-devadore wiki!

................#  sinon ça crache ❌

***
commenter dans le pom.xml (en attendant de pouvoir les faire cohabiter !)
* `<!--       <dependency>`
         `<groupId>org.springframework.boot</groupId>`
         `<artifactId>spring-boot-starter-security</artifactId>`
      `</dependency>-->`

* `<!--       <dependency>`
         `<groupId>org.springframework.security</groupId>`
         `<artifactId>spring-security-test</artifactId>`
         `<scope>test</scope>`
      `</dependency>-->`

***

* Pour lancer le projet "starter" (4/21/203) il faut dans le fichier "application .properties" faire pointer la base de donnée sur un schéma (par ex. quizz4all) et une table (par ex. user) et entrer vos valeurs personnelles (name + pswd).

***

* ici j'ai utiliser un schéma `quizz4all` et pointé sur une table `user`(`id`, `firstname`, `lastname`, `email`) et initialisé la bd (cf. spring.sql.init.mode et spring.jpa.hibernate.ddl-auto).
 
`spring.datasource.url=jdbc:mysql://localhost:3306/quizz4all?serverTimezone=GMT`
`spring.datasource.username=lateam`
`spring.datasource.password=devAdore`
`spring.jpa.show-sql=true`
`spring.jpa.hibernate.ddl-auto=none`
`spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect`
`spring.sql.init.mode=always`

***
> Créer un fichier => backend/src/main/resources/database/schema.sql
-- -----------------------------------------------------
-- Schema quizz4all
-- -----------------------------------------------------
SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';


CREATE SCHEMA IF NOT EXISTS `quizz4all` DEFAULT CHARACTER SET utf8 ;
USE `quizz4all` ;

-- -----------------------------------------------------
-- Table `quizz4all`.`role`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`role` (
                                                  `id` INT NOT NULL AUTO_INCREMENT,
                                                  `role` VARCHAR(45) NULL,
    PRIMARY KEY (`id`))
    ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `quizz4all`.`quiz_room`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`quiz_room` (
    `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
    `pin` INT(6) NULL,
    `status` ENUM('active', 'inactive') NULL DEFAULT 'inactive',
    `user_create_quiz_play` TINYINT(1) NULL DEFAULT 0,
    `startAt` DATETIME NULL,
    `endAt` DATETIME NULL,
    PRIMARY KEY (`id`),
    UNIQUE INDEX `pin_UNIQUE` (`pin` ASC) VISIBLE)
    ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `quizz4all`.`answer`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`answer` (
    `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
    `content_answer` TEXT NULL DEFAULT NULL,
    `correct` TINYINT(1) NULL DEFAULT 1,
    PRIMARY KEY (`id`))
    ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `quizz4all`.`question`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`question` (
    `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
    `type` VARCHAR(45) NOT NULL,
    `content` TEXT NULL DEFAULT NULL,
    `image` VARCHAR(255) NULL,
    `answer_id` BIGINT(20) NOT NULL,
    `timer` INT(11) NULL,
    PRIMARY KEY (`id`, `answer_id`),
    INDEX `fk_question_answer1_idx` (`answer_id` ASC) VISIBLE,
    CONSTRAINT `fk_question_answer1`
    FOREIGN KEY (`answer_id`)
    REFERENCES `quizz4all`.`answer` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
    ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `quizz4all`.`quiz`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`quiz` (
    `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
    `title` VARCHAR(45) NULL,
    `question_id` BIGINT(20) NOT NULL,
    `quiz_room_id` BIGINT(20) NOT NULL,
    `created_at` DATETIME NOT NULL,
    `update_at` DATETIME NULL,
    PRIMARY KEY (`id`, `question_id`, `quiz_room_id`),
    INDEX `fk_quiz_question1_idx` (`question_id` ASC) VISIBLE,
    INDEX `fk_quiz_quiz-room1_idx` (`quiz_room_id` ASC) VISIBLE,
    CONSTRAINT `fk_quiz_question1`
    FOREIGN KEY (`question_id`)
    REFERENCES `quizz4all`.`question` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
    CONSTRAINT `fk_quiz_quiz-room1`
    FOREIGN KEY (`quiz_room_id`)
    REFERENCES `quizz4all`.`quiz_room` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
    ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `quizz4all`.`user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`user` (
    `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
    `firstname` VARCHAR(45) NULL,
    `lastname` VARCHAR(45) NULL,
    `birthdate` DATETIME NOT NULL,
    `email` VARCHAR(255) NULL,
    `password` VARCHAR(255) NULL,
    `avatar` VARCHAR(255) NULL,
    `role_id` INT NOT NULL,
    `quiz_id` BIGINT(20) NOT NULL,
    `quiz_room_id` BIGINT(20) NOT NULL,
    `Score` INT(11) NULL DEFAULT 0,
    PRIMARY KEY (`id`, `role_id`, `quiz_id`, `quiz_room_id`),
    INDEX `fk_user_role_idx` (`role_id` ASC) VISIBLE,
    INDEX `fk_user_quiz-room1_idx` (`quiz_room_id` ASC) VISIBLE,
    INDEX `fk_user_quiz1_idx` (`quiz_id` ASC) VISIBLE,
    CONSTRAINT `fk_user_role`
    FOREIGN KEY (`role_id`)
    REFERENCES `quizz4all`.`role` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
    CONSTRAINT `fk_user_quiz-room1`
    FOREIGN KEY (`quiz_room_id`)
    REFERENCES `quizz4all`.`quiz_room` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
    CONSTRAINT `fk_user_quiz1`
    FOREIGN KEY (`quiz_id`)
    REFERENCES `quizz4all`.`quiz` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
    ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `quizz4all`.`categorie`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`categorie` (
    `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
    `name` VARCHAR(45) NULL,
    PRIMARY KEY (`id`))
    ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `quizz4all`.`categorie_has_quiz`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `quizz4all`.`categorie_has_quiz` (
    `categorie_id` BIGINT(20) NOT NULL,
    `quiz_id` BIGINT(20) NOT NULL,
    PRIMARY KEY (`categorie_id`, `quiz_id`),
    INDEX `fk_categorie_has_quiz_quiz1_idx` (`quiz_id` ASC) VISIBLE,
    INDEX `fk_categorie_has_quiz_categorie1_idx` (`categorie_id` ASC) VISIBLE,
    CONSTRAINT `fk_categorie_has_quiz_categorie1`
    FOREIGN KEY (`categorie_id`)
    REFERENCES `quizz4all`.`categorie` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
    CONSTRAINT `fk_categorie_has_quiz_quiz1`
    FOREIGN KEY (`quiz_id`)
    REFERENCES `quizz4all`.`quiz` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
    ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

***

*** 
> créer du contenu à afficher => backend/src/main/resources/database/data.sql

/*LES INSERT DANS CETTE ORDRE POUR EVITER LES CONTRAINTES FK ... VERIFIER QUE LES ID CORRESPONDENT*/

/*ROLE TABLE*/
INSERT INTO `quizz4all`.`role` (`role`) VALUES
    ('admin'),
    ('user'),
    ('anonymous');

/*CATEGORIE TABLE*/
INSERT INTO quizz4all.categorie (name) VALUES
    ('Géographie'),
    ('Sports'),
    ('IT');
/*ANSWER TABLE*/
INSERT INTO `quizz4all`.`answer` (`content_answer`, `correct`) VALUES
    ('Paris', 1),
    ('Tokyo', 0),
    ('New York', 0),
    ('Python', 1),
    ('Java', 0),
    ('C++', 0),
    ('2023', 1),
    ('2024', 0),
    ('2025', 0);

/*QUESTION TABLE*/
INSERT INTO `quizz4all`.`question` (`type`, `content`, `image`, `answer_id`, `timer`) VALUES
    ('Choix unique', 'Quelle est la capitale de la France ?', NULL, 1, 5),
    ('Choix unique', 'Quel est le langage de programmation le plus populaire ?', NULL, 4, 5),
    ('Choix unique', 'En quelle année aura lieu la prochaine Coupe du monde ?', NULL, 7, 15);

/*QUIZ TABLE*/
INSERT INTO `quizz4all`.`quiz` (`title`, `question_id`, `quiz_room_id`, `created_at`) VALUES
    ('Capitales mondiales', 1, 1, '2023-05-01 08:30:00'),
    ('Langages de programmation', 2, 2, '2023-05-01 09:30:00'),
    ('Sport aléatoire', 3, 3, '2023-05-02 12:30:00');

/*QUIZ ROOM TABLE*/
INSERT INTO `quizz4all`.`quiz_room` (`pin`, `status`, `user_create_quiz_play`, `startAt`, `endAt`) VALUES
    (123456, 'active', 1, '2023-05-01 09:00:00', '2023-05-01 10:00:00'),
    (654321, 'inactive', 0, '2023-05-02 13:00:00', '2023-05-02 14:00:00'),
    (111222, 'active', 1, '2023-05-03 11:00:00', '2023-05-03 12:00:00');

/*USER TABLE*/
INSERT INTO `user` (`firstname`, `lastname`, `birthdate`, `email`, `password`, `avatar`, `role_id`, `quiz_room_id`, `quiz_id`, `score`) VALUES
    ('Admin', 'Admin', '1990-05-21 00:00:00', 'admin@gmail.com', 'admin', 'https://example.com/avatar1.jpg', 1, 1, 1, 954),
    ('User1', 'User1', '1995-09-12 00:00:00', 'user1@yahoo.com', 'user1', 'https://example.com/avatar2.jpg', 2, 2, 2, 978),
    ('User2', 'User2', '1987-11-02 00:00:00', 'user2@hotmail.com', 'user2', 'https://example.com/avatar3.jpg', 2, 1, 2, 1045);

***
***

* rebuild le projet et le toutime
* run le bonzin (spring + angular)


***
> Résultat attendu 👍 
![image](https://user-images.githubusercontent.com/102355464/233784903-3e2f6bd1-e92c-4cae-b40a-fd6f679f68c9.png)



# 📦DB BLUE PRINT
<img width="542" alt="Untitled" src="https://github.com/mtvs-server-second-study/developer-agency/assets/125876896/e15e9ab4-98a7-4b0d-a728-0cc42ebf5166">      
  
  
# CREATE SQL QUERY

```
create database developerdb;
use developerdb;

CREATE TABLE `User` (
	`userEmail`	varchar(50)	NOT NULL,
	`userName`	varchar(20)	NOT NULL,
	`userPwd`	varchar(20)	NOT NULL,
	`userBirth`	varchar(10)	NOT NULL,
	`userPhone`	varchar(20)	NOT NULL,
   PRIMARY KEY (`userEmail`)
);

CREATE TABLE `TechStack` (
    `techSeq` int auto_increment NOT NULL,
    `techName` varchar(30) NOT NULL,
    PRIMARY KEY (`techSeq`)
);

CREATE TABLE `UserSkill` (
    `userEmail` varchar(50) NOT NULL,
    `techSeq` int NOT NULL,
    `proficiency` varchar(10) NULL,
    PRIMARY KEY (`userEmail`, `techSeq`),
    FOREIGN KEY (`userEmail`) REFERENCES `User` (`userEmail`),
    FOREIGN KEY (`techSeq`) REFERENCES `TechStack` (`techSeq`)
);

CREATE TABLE `Board` (
	`boardSeq`	int auto_increment NOT NULL,
	`userEmail`	varchar(50)	NOT NULL,
	`title`	varchar(100)	NOT NULL,
	`threePoem`	varchar(100)	NOT NULL,
	`salary`	int	NOT NULL,
	`profile`	longBlob	NULL,
	`gitContribution` longText NULL,
    PRIMARY KEY (`resumeSeq`, `userEmail`),
    FOREIGN KEY (`userEmail`) REFERENCES `User` (`userEmail`)
);

insert into User (userEmail, userName, userPwd, userBirth, userPhone)
values ('admin@naver.com', '관리자', '!admin1234', '2023-05-30', '010-1234-1234');

INSERT INTO TechStack (techName)
VALUES ('Java'), ('JavaScript'), ('Python'), ('Kotlin'), ('Swift'), ('TypeScript'),
       ('C'), ('C++'), ('ReactJS'), ('Redux'), ('VueJS'), ('AngularJS'), ('NextJS'),
       ('Spring'), ('NodeJS'), ('NestJS'), ('Unity'), ('Flask'), ('MySQL'), ('MongoDB');
```
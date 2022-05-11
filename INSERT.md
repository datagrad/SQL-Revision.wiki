# INSERT Statement

```
USE Sakila;
```
Create a Sample Table:
```
CREATE TABLE Actor_trial (
  actor_id smallint(5) unsigned NOT NULL AUTO_INCREMENT,
  first_name varchar(45) NOT NULL,
  last_name varchar(45) NULL,
  last_update timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP 
		ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (actor_id)
);
```
-- --------------------------------------
## Insert Single Row
-- --------------------------------------

* Type 1

```
INSERT INTO sakila.Actor_trial (first_name,last_name,last_update)
VALUES ('Kamal','Kumar','2013-04-15');
```

* Type 2
```
INSERT INTO sakila.Actor_trial 
VALUES (DEFAULT,'Akshay','Kumar','2013-04-16');
```
* Type 3
```
INSERT INTO sakila.Actor_trial (first_name,last_name)
VALUES ('Amitabh','Bachan');
```
-- Last_updated column takes the default value in above case

```
INSERT INTO sakila.Actor_trial (first_name)
VALUES ('Kamal');
```

```
-- Error as First Name is restricted to "NOT NULL"
INSERT INTO sakila.Actor_trial (last_name)
VALUES ('Kumar');
```

```
INSERT INTO sakila.Actor_trial (first_name,last_name,last_update)
VALUES ('Amir',NULL,DEFAULT);
```

-- --------------------------------------
## Insert Multiple Values
-- --------------------------------------

```
INSERT INTO sakila.Actor_trial (first_name,last_name,last_update)
VALUES 	('Kamal','Kumar','2007-02-12'),
		('Rhul','Roy','2015-12-31'),
		('Rajat','Kapoor','2011-11-21');
```

-- --------------------------------------
## Insert Using Subquery
-- --------------------------------------
```
INSERT INTO sakila.Actor_trial (first_name,last_name,last_update)
SELECT first_name,last_name,last_update
FROM actor
WHERE first_name = 'Nick';
```

-- --------------------------------------
## Clean up the data
-- --------------------------------------

```
DROP TABLE Actor_trial;
```


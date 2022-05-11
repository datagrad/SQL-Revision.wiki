-- UPDATE Statement
USE Sakila;

-- Populate Sample Table
drop Table if exists Actor_trial;
CREATE TABLE Actor_trial (
  actor_id smallint(5) unsigned NOT NULL AUTO_INCREMENT,
  first_name varchar(45) NOT NULL,
  last_name varchar(45) NULL,
  last_update timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP 
				ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (actor_id)
);
INSERT INTO sakila.Actor_trial (first_name,last_name,last_update)
SELECT first_name,last_name,last_update
FROM sakila.actor;

Select * from actor;

-- Update Single Row Single Column
UPDATE 	sakila.Actor_trial
SET 	first_name = 'Kamal'
WHERE 	actor_id = 1;
UPDATE 	sakila.Actor_trial
SET 	last_name = 'Kumar'
WHERE 	actor_id = 1;

-- Check Data
SELECT *
FROM sakila.Actor_trial;

-- Update Single Row Multiple Column
UPDATE 	sakila.Actor_trial
SET 	first_name = 'Kamal',last_name = 'Kumar'
WHERE 	actor_id = 2;

-- Check Data
SELECT *
FROM sakila.Actor_trial;

-- Update Multiple Rows Single Column
UPDATE 	sakila.Actor_trial
SET 	first_name = 'Kamal' 
WHERE 	actor_id IN (3,4,5);

-- Check Data
SELECT *
FROM sakila.Actor_trial;

-- Update Multiple Rows Multiple Columns
UPDATE 	sakila.Actor_trial
SET 	first_name = 'Kamal',
		last_name = 'Kumar',
		last_update = DEFAULT 
WHERE 	actor_id IN (6,7,8);

-- Check Data
SELECT *
FROM sakila.Actor_trial;

-- Update using SELECT Statement
UPDATE sakila.Actor_trial
SET first_name = 'Akshay'
WHERE actor_id IN (SELECT actor_id
					FROM film_actor
					WHERE film_id = 1);

-- Check Data
SELECT *
FROM Actor_trial;

-- Clean up
DROP TABLE Actor_trial;

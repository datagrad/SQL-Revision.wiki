DDL (Data Definition Language) is used to define the database structure such as tables.
It includes three statements such as CREATE, ALTER, and DROP.

### CREATE

* `CREATE TABLE Table_Name()`
* `CREATE TABLE IF NOT EXISTS Table_Name()`
   * Using `IF NOT EXIST` doesn't throw an error but sends a warning if a table with same name already exists in Database.


***
#### SYNTAX:

```
CREATE TABLE IF NOT EXISTS Table_Name (
  Clm_1 Data_type Constraint,
  Clm_2 Data_type Constraint,
  Clm_3 Data_type Constraint
)
```
***


***

```
CREATE TABLE IF NOT EXISTS `agents` (

  `AGENT_CODE` varchar(6) NOT NULL DEFAULT '',

  `AGENT_NAME` varchar(40) DEFAULT NULL,

  `WORKING_AREA` varchar(35) DEFAULT NULL,

  `COMMISSION` decimal(10,2) DEFAULT NULL,

  `PHONE_NO` varchar(15) DEFAULT NULL,

  `COUNTRY` varchar(25) DEFAULT NULL,

  PRIMARY KEY (`AGENT_CODE`)

);
```
<img width="269" alt="image" src="https://user-images.githubusercontent.com/73750698/166128282-e898ef6d-a3c5-4bcf-964f-55a65e30ae2f.png">


***


ALTER

DROP
# Schema of the PostgresQL database, which consists of 5 tables storing information on users, games, and the interactions between them.

## Tables in Database

### Users
|  column name | data type  | details   |
|---|---|---|
| id | integer  | not null, primary key  |
| username  | varchar(25)  | not null, unique |
| hashedPassword  | varchar  | not null |
| email  | varchar(50)  | not null, unique |


### Games
|  column name | data type  | details   |
|---|---|---|
| id | integer  | not null, primary key  |
|  name | varchar(100)  | not null |
|  description | text  | not null |
|  platform | varchar(25)  | not null |
|  publisher | varchar(50)  | not null |



### Collections
|  column name | data type  | details   |
|---|---|---|
| id | integer  | not null, primary key  |
| name | varchar(50)  | not null |
| userId | integer  | not null |

* foreignKey userId references Users.id


### Reviews
|  column name | data type  | details   |
|---|---|---|
| id | integer  | not null, primary key  |
| title | varchar(100)  | not null  |
| rating | integer  | not null  |
| content | text  | not null  |
| gameId | integer  | not null  |
| userId | integer  | not null  |


* foreignKey userId references Users.id
* foreignKey gameId references Games.id



### GameCollectionConnections
|  column name | data type  | details   |
|---|---|---|
| id | integer  | not null, primary key  |
| collectionId | integer  | not null  |
| gameId | integer  | not null  |

* foreignKey gameId references Games.id
* foreignKey collectionId references Collections.id



## Schema Diagram
![](https://github.com/......png)



# Users

| **Column Header** | **Data type**     |    **Details**       |
| -------------     | -------------     | -------------        |
| id                | integer           | not null, PK         |
| username          | string(25)        | not null, unique     |
| hashedPassword    | string            | not null             |
| email             | string(50)        | not null, unique     |

 



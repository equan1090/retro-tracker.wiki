# Users

| **Column Header** | **Data type**     |    **Details**       |
| -------------     | -------------     | -------------        |
| id                | integer           | not null, PK         |
| username          | string(25)        | not null, unique     |
| hashedPassword    | string            | not null             |
| email             | string(50)        | not null, unique     |

 



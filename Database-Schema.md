MVP Database Schema (based on minimum requirements)

![the auto show db](https://user-images.githubusercontent.com/11577850/144934751-6c381dcc-50ec-4ae5-b61d-6df2eec8032a.png)

https://dbdiagram.io/d/61ae900c8c901501c0e382f4

Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer       | not null, pk |
| email          | varchar   | not null, unique      |
| username       | varchar   | not null, unique      |
| hashedPassword | bytea   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |

Photos
| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| id                   | integer       | not null, pk |
| photoUploaderId        | integer       | not null, fk |
| photoTitle          | varchar   | not null              |
| photoDescription       | varchar   | not null              |
| photoUrl | varchar   | not null              |
| createdAt            | timestamp | not null              |
| updatedAt            | timestamp | not null              |

- photoUploaderId references the Users table.

Comments
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer       | not null, pk |
| photoId         | integer       | not null, fk |
| commentAuthorId | integer   | not null, fk |
| commentBody     | varchar   | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |

- photoId references the Stories table.
- commentAuthorId references the Users table.
## User
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| email         | string      | not null, unique          |
| username      | string      | not null, indexed, unique |
| hashed_password | string    | not null                  |
| description   | string      | not null                  |
| avatarId      | integer     | not null, foreign key references Avatars(id) |

## Avatars
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- | 
| id            | integer (serial) | not null, primary key |
| name          | string      | not null                  | 
| avatarImg     | url         | not null                  |


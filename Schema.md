## User
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| email         | string      | not null, unique          |
| username      | string      | not null, indexed, unique |
| hashed_password | string    | not null                  |
| description   | string      | not null                  |
| game_title    | string      | default "need to update"  |
| platform      | string      | default "need to update"  |
| matches       | integer[]   |                           |

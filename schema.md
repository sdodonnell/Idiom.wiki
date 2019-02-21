# Database Schema

## `users`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| id              | integer       | not null, primary key |
| name            | string        | not null              |
| email           | string        | not null              |
| password_digest | string        | not null              |
| session_token   | string        | not null              |


## `stories`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| id              | integer       | not null, primary key |
| title           | string        | not null              |
| body            | text          | not null              |
| topic           | string        |                       |
| user_id         | integer       | not null, foreign key |
  

## `comments`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| id              | integer       | not null, primary key |
| user_id         | integer       | not null              |
| story_id        | integer       | not null              |


## `likes`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| id              | integer       | not null, primary key |
| user_id         | integer       | not null, foreign key |
| story_id        | integer       | not null, foreign key |


## `bookmarks`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| id              | integer       | not null, primary key |
| body            | text          | not null              |
| user_id         | integer       | not null, foreign key |
| story_id        | integer       | not null, foreign key |
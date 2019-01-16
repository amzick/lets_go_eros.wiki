# Schema

## users

| **column name**     | **data type** | **details   **                |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null                  |
| fname           | string    | not null                  |
| birthday        | date      | not null                  |
| location        | integer   | not null, 5 chars         |
| summary         | text      | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

Potential associations: gender, answered_questions, unanswered_questions, images, profile_picture, crushes, admirers, matches


## gender
To provide greater flexibility it makes sense to implement a gender table and check inclusion at the model level:

| **column name** | **data type** | **details**                                       |
|-------------|-----------|-----------------------------------------------|
| id          | integer   | not null, primary key                         |
| user_id     | integer   | not null, indexed                             |
| gender      | string    | not null, check inclusion in array of options |
| created_at  | datetime  | not null                                      |
| updated_at  | datetime  | not null                                      |

## images

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, indexed         |
| src_url     | string    | not null, indexed, unique |
| primary     | boolean   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## hearts
A joins table mapping which users 'heart' (like) whom:

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| admirer_id  | integer   | not null, indexed     |
| crush_id    | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## questions
The category will be used in the matchmaking algorithm (considering making category its own table):

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| question    | text      | not null, indexed, unique |
| category    | string    | not null, indexed         |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## answers
The value will be used in the matchmaking algorithm:

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| question_id | integer   | not null, indexed     |
| answer      | string    | not null              |
| value       | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## responses
The weight will be used as a multiplier in the matchmaking algorithm:

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| question_id | integer   | not null, indexed     |
| answer_id   | integer   | not null, indexed     |
| weight      | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## looking_for (bonus)
Similar to gender, the user would select a 'looking for' from a checkbox form of options, with a seperate non monogamy toggle:

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| looking_for    | string    | not null, indexed     |
| non_monogomous | boolean   | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
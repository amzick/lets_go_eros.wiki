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
| summary         | text      | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## gender

| **column name** | **data type** | **details**                                       |
|-------------|-----------|-----------------------------------------------|
| id          | integer   | not null, primary key                         |
| user_id     | integer   | not null, indexed                             |
| gender      | string    | not null, check inclusion in array of options |

## images

## hearts

## questions

## answers

## responses

## looking_for
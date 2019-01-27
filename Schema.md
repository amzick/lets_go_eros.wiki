# Schema

## users

| **column name**     | **data type** | **details**       |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null                  |
| birthday        | date      | not null                  |
| location        | integer   | not null, 5 chars         |
| summary         | text      |                           |
| height_in_inches| integer   |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

```
validate :age > 18
has_many :answered_questions, :unanswered_questions, :images, :genders, :interested_in, :looking_for, :crushes, :admirers, :matches, :messages
has_many :match_percentages

def profile_picture
  # the image where profile picture is 'true'
end

def match_percentage_with(user)
  # this will be a pretty complicated function that I'm thinking about making a module
end

def traits(category = nil)
  # this function will return a user's 'score' for a particular category. for example, if a user tends to answer religious questions in a manner that determines they are a religious person, that user's 'religion' score will be higher overall. This will allow us to compare users by questions they haven't necessarily both answered but are in the same category
  # passing no category argument will return a hash (or array?) mapping each category its score
end

def age
   #calculates age by subtracting birthdate from todays date
end
```


## images

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, indexed         |
| src_url     | string    | not null, indexed, unique |
| primary     | boolean   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


## gender

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| gender      | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## gender joins table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| gender_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## race

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| race        | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## race joins table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| race_id     | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## messages

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| opened      | boolean   | not null, indexed     |
| sender_id   | integer   | not null, indexed     |
| body        | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## hearts
A joins table mapping which users 'heart' (like) whom:

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| admirer_id  | integer   | not null, indexed     |
| crush_id    | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## categories

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| category    | text      | not null, indexed, unique |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

```
has_many :questions
```

## category_scores

This joins table will keep track of a users category scores (based on question answers) for easy access when calculating match percentages with other users.

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null                  |
| category_id | integer   | not null                  |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

 
## questions
questions will always be presented as 'strongly disagree' to 'strongly agree'. the inversion boolean allows the values to be mapped in the opposite direction relative to the category. for example, in the 'extroversion' category, the question 'do you prefer to be alone' would be inverted, so that a strong agreement would receive a lower value (compared to say, 'are you the life of the party?', where strong agreement would indicate extroversion)

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| question    | text      | not null, indexed, unique |
| inversion   | boolean   | not null, default=false   |
| category_id | integer   | not null, indexed         |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

```
belongs_to :category
has_many :answers
```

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

```
belongs_to :questions
```

## responses
The weight will be used as a multiplier in the matchmaking algorithm:

| column name           | data type | details               |
|-----------------------|-----------|-----------------------|
| id                    | integer   | not null, primary key |
| user_id               | integer   | not null, indexed     |
| answer_id             | integer   | not null, indexed     |
| preferred_answer_id   | integer   | not null, indexed     |
| weight                | integer   | not null              |
| created_at            | datetime  | not null              |
| updated_at            | datetime  | not null              |

```
belongs_to :user
belongs_to: question, through: answer
```

## match percentages

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, primary key |
| match_id    | integer   | not null, indexed     |
| percentage  | integer   | not null, indexed     |

```
belongs_to :user 
```

## looking_for (bonus) 
the user would select a 'looking for' from a checkbox form of options, with a seperate non monogamy toggle:

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| looking_for    | string    | not null, indexed     |
| non_monogomous | boolean   | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
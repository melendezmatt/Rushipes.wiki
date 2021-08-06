![dbschema](https://user-images.githubusercontent.com/79602970/128453717-b5a25145-3970-4b45-84b2-4add19556afd.PNG)

## `users`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| first_name     | string(30)| not null                  |
| last_name      | string(30)| not null                  |
| username       | string(50)| not null, unique          |
| email          | string(50)| not null, unique          |
| hashedPassword | string    | not null                  |

## `pantries`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | not null, primary key     |
| user_id            | integer   | not null, foreign key     |
| ingredients_id     | integer   | not null, foreign key     |

* `user_id` references `users.id`
* `ingredients_id` references `ingredients.id`

## `ingredients`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | not null, primary key     |
| user_id            | integer   | not null, foreign key     |
| pantry_id          | integer   | not null, foreign key     |
| about              | textarea  | not null                  |
| calories           | integer   | not null                  |
| protein            | integer   | not null                  |
| sugar              | integer   | not null                  |

* `user_id` references `users.id`
* `pantry_id` references `pantries.id`

## `recipes`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | not null, primary key     |
| user_id            | integer   | not null, foreign key     |
| ingredients_id     | integer   | not null, foreign key     |
| instructions       | textarea  | not null                  |

* `user_id` references `users.id`
* `ingredients_id` references `ingredients.id`


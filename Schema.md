# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `phone_number`    | string    | indexed, unique           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `email, unique: true`
+ index on `phone_number, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
+ `has_many saved_restaurants`

## `restaurants` 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `description` | text      | not null              |
| `address`     | string    | not null              |
| `tables`      | integer   | not null              |
| `menu`        | text      | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
+ index on `name`
+ `has many reservations`
+ `has many reviews` 

## `reservations` 
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `user_id`       | big_int   | not null, foreign key, indexed |
| `restaurant_id` | big_int   | not null, foreign key, indexed |
| `date`          | datetime  | not null                       |
| `party_size`    | integer   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
+ index on `user_id, unique: true`
+ index on `restaurant_id, unique: true`
+ `belongs to restaurant, user`

## `reviews`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | big_int   | not null, foreign key, indexed |
| `restaurant_id`   | big_int   | not null, foreign key, indexed |
| `comment`         | text      | not null                       |
| `overall_rating`  | integer   | not null                       |
| `food_rating`     | integer   | not null                       |
| `service_rating`  | integer   | not null                       |
| `ambience_rating` | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ index on `[user_id, restaurant_id] unique: true`
+ `belongs to restaurant, user`

## `saves`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `user_id`       | big_int   | not null, foreign key, indexed |
| `restaurant_id` | big_int   | not null, foreign key, indexed |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
+ index on `user_id, unique: true`
+ index on `restaurant_id, unique: true`
+ `belongs to restaurant, user`






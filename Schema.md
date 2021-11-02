# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `name`            | string    | not null, indexed         |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `name`
  + this is a modifiable name, users use email to login/sign up
+ index on `session_token, unique: true`

## `shops`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed, unique      |
| `description` | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `name`, unique: true

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `reviewer_id` | integer   | not null, indexed, foreign key |
| `item_id`     | integer   | not null, indexed, foreign key |
| `rating`      | integer   | not null                       |
| `content`     | text      | optional                       |
| `upvote`      | boolean   | not null, default: false       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `reviewer_id`
  + refers to `users` table, a review belongs to a user
+ index on `item_id`
  + refers to `items` table, a review belongs to an item

## `items`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `shop_id`     | integer   | not null, indexed, foreign key |
| `category_id` | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `image_url`   | text      | not null                       |
| `price`       | integer   | not null                       |
| `options`     | string    |                                |
| `favorite`    | boolean   | not null, default: false       |
| `fav_count`   | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `shop_id`
  + refers to `shops` table
+ index on `category_id`
  + refers to `categories` table
+ `options` column is for users to select the size/type of item (optional column)

## `carts`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `user_id`
  + refers to `users` table

## `cart_items`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `cart_id`    | integer   | not null, indexed, foreign key |
| `item_id`    | integer   | not null, indexed, foreign key |
| `quantity`   | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ join table for `carts` and `items`
+ index on `cart_id`
  + refers to `carts` table
+ index on `item_id`
  + refers to `items` table

# Bonus Features

## `categories`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `favorites`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `liker_id`   | integer   | not null, indexed, foreign key |
| `item_id`    | integer   | not null, indexed, foreign key |
| `shop_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index at `liker_id`
  + refers to `users` table
+ index at `item_id`
  + refers to `items` table
+ index at `shop_id`
  + refers to `shops` table

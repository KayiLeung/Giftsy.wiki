## `user`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `session_token`   | string        | not null, indexed, unique |
| `name`            | string        | not null, indexed         |
| `birthday`        | date          | not null                  |
| `password_digest` | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on email, unique: true
* index on name
* index on session_token, unique: true

//index on foreign keys and columns that you will frequently search by

## `products`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | string    | not null, primary key |
| `title`       | string    | not null              |
| `description` | string    | not null              |
| `price`       | integer   | not null              |
| `created_at`  | integer   | not null              |
| `updated_at`  | integer   | not null              |

* index on title

## `shopping_cart`

| column        | date type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `products_id` | integer   | not null, indexed, foreign key |
| `buyer_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | integer   | not null                       |
| `updated_at`  | integer   | not null                       |

## `categories`

| column       | date type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `categories` | string    | not null, indexed, foreign key |
| `created_at` | integer   | not null                       |
| `updated_at` | integer   | not null                       |


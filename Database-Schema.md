## `user`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `session_token`   | string        | not null, indexed, unique |
| `fname`           | string        | not null                  |
| `lname`           | string        | not null                  |
| `password_digest` | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`


## `products`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | string    | not null, primary key          |
| `title`         | string    | not null                       |
| `description`   | string    | not null                       |
| `quantity`      | string    | not null                       |
| `catergory_id`  | integer   | not null, indexed, foreign key |
| `seller_id`     | integer   | not null, indexed, foreign key |
| `price`         | integer   | not null                       |
| `created_at`    | integer   | not null                       |
| `updated_at`    | integer   | not null                       |

* index on seller_id
* `catergory_id` references `catergories`
* `seller_id` references `users`

## `orders`
| column name  | date type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `buyer_id`   | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `seller_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `seller_id`, `buyer_id`, and `product_id`
* `products_id` references `products`
* `buyer_id` references `users`
* `seller_id` references `users`

## `shopping_cart`

| column        | date type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `products_id` | integer   | not null, indexed, foreign key |
| `buyer_id`    | integer   | not null, indexed, foreign key |
| `quantity`    | integer   | not null                       |
| `created_at`  | integer   | not null                       |
| `updated_at`  | integer   | not null                       |

* `products_id` references `products`
* `buyer_id` references `users`

## `categories`

| column       | date type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `category`   | string    | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `created_at` | integer   | not null                       |
| `updated_at` | integer   | not null                       |
* `products_id` references `products`

## `rating`

| column       | date type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `score`      | integer   | not null                       |
| `buyer_id`   | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `created_at` | integer   | not null                       |
| `updated_at` | integer   | not null                       |

* `buyer_id` references `users`
* `products_id` references `products`

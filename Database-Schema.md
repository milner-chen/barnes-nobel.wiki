## `users`
| column name       |  data type  |  details                  |
|-------------------|-------------|---------------------------|
| `id`              | bigint      | not null, primary key     |
| `username`        | string      | not null, indexed, unique |
| `email`           | string      | not null, indexed, unique |
| `password digest` | string      | not null                  |
| `session token`   | string      | not null, indexed, unique |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many products`
- `has_many cart_items`
- `has_many wishlists`

## `products`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | bigint      | not null, primary key          |
| `seller_id`   | string      | not null, indexed, foreign key |
| `name`        | string      | not null                       |
| `price`       | float       | not null                       |
| `description` | text        | not null                       |
| `category`    | string      | not null, indexed              |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |
- index on `seller_id`
- index on `category`
//- `seller_id` references `user`
- `belongs_to seller`

## `cart_items`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | bigint      | not null, primary key          |
| `user_id`     | bigint      | not null, indexed, foreign key |
| `product_id`  | bigint      | not null, indexed, foreign key |
| `quantity`    | integer     | not null                       |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |
- index on `user_id`
- index on `product_id`
- `user_id` references `user`
- `product_id` references `product`
- `belongs_to user`
- `belongs_to product`

## `wishlists`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | bigint      | not null, primary key          |
| `user_id`     | bigint      | not null, indexed, foreign key |
| `name`        | string      | not null, unique               |
| `description` | text        | not null                       |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |
- index on `user_id`
- `belongs_to user`
- `has_many wishlist_items`

## `wishlist_items`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | bigint      | not null, primary key          |
| `wishlist_id` | bigint      | not null, indexed, foreign key |
| `product_id`  | bigint      | not null, indexed, foreign key |
| `in_cart`     | boolean     | not null                       |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |
- index on `wishlist_id`
- index on `product_id`
- `belongs_to wishlist`
- `belongs_to product`

(new addition)
## `sellers`
| `column name` | `data type` | `details`             |
|---------------|-------------|-----------------------|
| `id`          | bigint      | not null, primary key |
| `bio`         | text        | not null              |
| `created_at`  | datetime    | not null              |
| `updated_at`  | datetime    | not null              |
- `has_many products`
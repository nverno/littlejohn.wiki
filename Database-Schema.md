
# FSP: Database Schema
---
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `      | string    | not null, indexed, unique
`money  `      |  float   | not null, default: 0
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- index on `email, unique: true`
- index on `username, unique: true`
- index on `session_token, unique: true`

## `stocks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`      | string    | not null, indexed, unique
`about`      | text    | not null, default: ''
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- index on `name, unique: true`

## `lists`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`      | string    | not null
`user_id`      | integer    | not null, indexed, foreign_key
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- index on `[:user_id, :name], unique: true`

## `list_stocks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`list_id`       | integer   | not null, indexed, foreign_key
`user_id`      | integer    | not null, indexed, foreign_key
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- `list_id` references `lists`
- index on `[:user_id, :list_id], unique: true`

## `stock_prices`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`stock_id`       | integer   | not null, indexed, foreign_key
`date`         | timestamp    | not null
`price`         | float   | not null
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `stock_id` references `stocks`

## `user_stocks`
column name     | data type | details
----------------|-----------|-----------------------
`id`       | integer   | not null, primary_key
`user_id`       | integer   | not null, indexed, foreign_key
`stock_id`       | integer   | not null, indexed, foreign_key
`shares`         | float    | not null, non-negative
`average_cost`  | float   | not null
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- `stock_id` references `stocks`
- index on `[:user_id, :stock_id], unique: true`

## `transactions`
column name     | data type | details
----------------|-----------|-----------------------
`id`       | integer   | not null, primary_key
`user_id`       | integer   | not null, indexed, foreign_key
`stock_id`       | integer   | not null, indexed, foreign_key
`value`         | float    | not null
`type`           | string | not null, in ['buy', 'sell']
`status`           | string | not null, in ['cancelled', 'filled', 'pending']
`filled_at`   | timestamp   | not null
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- `stock_id` references `stocks`
- note: `value` is shares for a sell and dollars for a buy

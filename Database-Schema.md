
# FSP: Database Schema
---
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `      | string    | not null, indexed, unique
`balance`      |  float   | not null, default: 0
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- index on `email, unique: true`
- index on `session_token, unique: true`

## `assets`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id`     | integer | not null, indexed, foreign_key
`symbol`      | string    | not null, indexed, unique
`name`        | string | not null
`asset_type`      | string    | not null, default: 'stock'
`amount`    | float | not null, default: 0
`average_cost` | float | not null, default: 0
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- index on `[:user_id, :symbol, :asset_type], unique: true`
- note: `asset_type` is just 'stock' for now, but could be expanded
  to include crypto, options, etc.
  
## `lists`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`      | string    | not null
`user_id`      | integer    | not null, indexed, foreign_key
`public`       | boolean     | default: false
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- index on `[:user_id, :name], unique: true`

## `list_assets`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`list_id`       | integer   | not null, indexed, foreign_key
`user_id`      | integer    | not null, indexed, foreign_key
`symbol`       | string | not null
`asset_type`         | string | not null, default: 'stock'
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- `list_id` references `lists`
- index on `[:user_id, :list_id], unique: true`
- index on `[:list_id, :symbol, :asset_type], unique: true`

## `transactions`
column name     | data type | details
----------------|-----------|-----------------------
`id`       | integer   | not null, primary_key
`user_id`       | integer   | not null, indexed, foreign_key
`amount`         | float    | not null
`symbol`       | string | not null
`asset_type`   | string | not null, default: 'stock'
`transaction_type`           | string | not null, in ['buy', 'sell', ...]
`status`           | string | not null, in ['cancelled', 'filled', 'pending']
`filled_at`   | timestamp   | not null
`created_at`   | timestamp    | not null
`updated_at`   | timestamp   | not null

- `user_id` references `users`
- note: `amount` is shares for a stock sale and dollars for a buy
- note: `transaction_type` could be extended to include options, crypto, etc.

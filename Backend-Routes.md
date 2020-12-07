# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user's information
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - update user info

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `lists`
+ `GET /api/lists` - returns relevant lists (filtered by `data`/`params`)
+ `GET /api/:user_id/lists` - return user lists
+ `POST /api/:user_id/lists` - create a list
+ `PATCH /api/lists/:id` - edit list
+ `DELETE /api/lists/:id` - delete list

### `stocks`
+ `GET /api/stocks` - returns relevant stocks (filtered by `data`/`params`)
+ `GET /api/stocks/:id` - returns stock data

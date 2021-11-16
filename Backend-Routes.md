# Backend Routes

## HTML
* `GET` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET` `/api/users` -returns the information of the current logged in user
* `POST` `/api/users` -sign up

### `session`
* `POST` `/api/session` -log in
* `DELETE` `/api/session` -log out

### `restaurants`
* `GET` `/api/restaurants` -return a list of restaurants
* `GET` `/api/restaurants/:id` -returns restaurant
* `GET` `/api/restaurants/:id/reviews` -returns all the reviews of the restaurant

### `reservations`
* `GET` `/api/reservations` -returns a list of reservations of the current logged in user
* `GET` `/api/reservations/:id` -returns a reservation of the current logged in user
* `POST` `/api/reservations` -creates a reservation of the current logged in user
* `PATCH` `/api/reservations/:id` -edits a reservation of the current logged in user
* `DELETE` `/api/reservations/:id` -removes a reservation of the current logged in user

### `reviews`
* `GET` `/api/reviews` -returns a list of reviews of the current logged in user
* `GET` `/api/reviews/:id` -returns a review of the current logged in user
* `POST` `/api/reviews` -creates a review of the current logged in user
* `PATCH` `/api/reviews/:id` -edits a review of the current logged in user
* `DELETE` `/api/reviews/:id` -removes a review of the current logged in user

### `favorites`
* `GET` `/api/favorites` -returns a list of favorited restaurants of the current logged in user
* `POST` `/api/favorites` -adds a restaurant to the list of favorited restaurants of the current logged in user
* `DELETE` `/api/favorites/:id` -removes a restaurant from the list of favorited restaurants of the current logged in user



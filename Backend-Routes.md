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

### `reservations`
* `GET` `/api/reservations` -returns a list of reservations of the current logged in user
* `GET` `/api/reservations/:id` -returns a reservation of the current logged in user
* `POST` `/api/reservations` -creates a reservation of the current logged in user
* `PATCH` `/api/reservations/:id` -edits a reservation of the current logged in user
* `DELETE` `/api/reservations/:id` -removes a reservation of the current logged in user





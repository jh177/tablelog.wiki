# Postgres Database Schema

## `users`
|column name   |data type   |details   |
|---|---|---|
|_`id`_   |integer   |not null, primary key   |
|_`email`_  |string   |not null, indexed, unique  |
|_`password_digest`_   |string   |not null   |
|_`session_token`_   |string   |not null, indexed, unique   |
|_`fname`_   |string   |not null   |
|_`lname`_   |string   |not null   |
|_`created_at`_   |datetime   |not null   |
|_`updated_at`_   |datetime   |not null   |

* index on `email, unique: true`
* index on `session_token, unique: true`


## `restaurants`
|column name   |data type   |details   |
|---|---|---|
|_`id`_   |integer   |not null, primary key   |
|_`name`_  |string   |not null  |
|_`description`_  |text   |not null  |
|_`category`_  |string   |not null  |
|_`address`_  |string   |not null  |
|_`location`_  |string   |not null  |
|_`created_at`_   |datetime   |not null   |
|_`updated_at`_   |datetime   |not null   |

* index on `[id, category]`

## `reservations`
|column name   |data type   |details   |
|---|---|---|
|_`id`_   |integer   |not null, primary key   |
|_`user_id`_  |integer   |not null, foreign key  |
|_`restaurant_id`_  |integer   |not null, foreign key  |
|_`date`_  |datetime   |not null  |
|_`time`_  |datetime   |not null  |
|_`party_size`_  |integer   |not null  |
|_`created_at`_   |datetime   |not null   |
|_`updated_at`_   |datetime   |not null   |

* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[restaurant_id, date, time]`
* index on `[user_id, restaurant_id, date, time]`


## `reviews`
|column name   |data type   |details   |
|---|---|---|
|_`id`_   |integer   |not null, primary key   |
|_`title`_  |string   |not null  |
|_`rating`_  |integer   |not null  |
|_`content`_  |text   |not null  |
|_`author_id`_  |integer   |not null, foreign key  |
|_`restaurant_id`_  |integer   |not null, foreign key  |
|_`created_at`_   |datetime   |not null   |
|_`updated_at`_   |datetime   |not null   |

* `author_id` references `users`
* `restaurant_id` references `restaurants`


## `favorites`
|column name   |data type   |details   |
|---|---|---|
|_`id`_   |integer   |not null, primary key   |
|_`user_id`_  |integer   |not null, foreign key  |
|_`restaurant_id`_  |integer   |not null, foreign key  |
|_`created_at`_   |datetime   |not null   |
|_`updated_at`_   |datetime   |not null   |

* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[user_id, restaurant_id]`
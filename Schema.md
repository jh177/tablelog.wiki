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
|_`city`_  |string   |not null  |
|_`created_at`_   |datetime   |not null   |
|_`updated_at`_   |datetime   |not null   |

* index on `[category]`
* index on `[id, category] unique:true`
* index on `[name, address] unique:true`

## `reservations`
|column name   |data type   |details   |
|---|---|---|
|_`id`_   |integer   |not null, primary key   |
|_`user_id`_  |integer   |not null, foreign key  |
|_`restaurant_id`_  |integer   |not null, foreign key  |
|_`date`_  |date  |not null  |
|_`time`_  |string   |not null  |
|_`party_size`_  |integer   |not null  |
|_`created_at`_   |datetime   |not null   |
|_`updated_at`_   |datetime   |not null   |

* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[user_id]`
* index on `[restaurant_id]`
* index on `[user_id, restaurant_id, date, time] unique: true`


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
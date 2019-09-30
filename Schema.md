# Database Schema

## `users`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string     |  not null, primary key |
| `password_digest` |string      |   not null |
| `session_token`      | string      |   not null, indexed, unique |
| `created_at` | datetime     |   not null|
| `updated_at` | datetime      |   not null|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `restaurants`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`      | string     |  not null, indexed |
| `phone_number` |string      |   not null, indexed, unique |
| `menu`      | json      |   not null |
| `restaurant_details`      | json      |   not null |
| `created_at` | datetime     |   not null|
| `updated_at` | datetime      |   not null|
* index on `[:phone_number, :name], unique: true`




## `ratings/reviews`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `restaurant_id`      | integer     |  not null, indexed, foreign key |
| `user_id` | integer     |   not null, indexed, foreign key|
| `rating` | json      |   not null |
| `description`      | text      |   |
| `created_at` | datetime     |   not null|
| `updated_at` | datetime      |   not null|
* index on `[:restaurant_id, :user_id], unique: true`
* `user_id` references `users`
* `restaurant_id` references `restaurants`


## `favorites`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `restaurant_id`      | integer     |  not null, indexed, foreign key |
| `user_id` | integer     |   not null, indexed, foreign key|

* index on `[:restaurant_id, :user_id], unique: true`
* `user_id` references `users`
* `restaurant_id` references `restaurants`

## `reservations`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `restaurant_id`      | integer     |  not null, indexed, foreign key |
| `user_id` | integer     |   not null, indexed, foreign key|
| `date`      | string      |   not null |
| `party_size`      | integer      |   not null |
| `occasion` | string     |   |
| `requests` | text      |   |
| `created_at` | datetime     |   not null|
| `updated_at` | datetime      |   not null|

* index on `[:restaurant_id, :user_id, :date], unique: true`
* `user_id` references `users`
* `restaurant_id` references `restaurants`
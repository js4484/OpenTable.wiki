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
| `description`      | text      |   not null |
| `cross_street`      | string      |   not null |
| `neighborhood`      | string      |   not null |
| `hours_of_operation`      | string      |   not null |
| `cuisine`      | string      |   not null |
| `dining_style`      | string      |   not null |
| `dress_code`      | string      |   not null |
| `parking_details`      | string      |   not null |
| `public_transit`      | string      |   not null |
| `payment_options`      | string      |   not null |
| `executive_chef`      | string      |   not null |
| `additional_tags`      | array      |   not null |
| `phone_number`      | string      |   not null |
| `private_party_facilities`      | string      |    |
| `private_party_contact`      | string      |    |
| `gift_card`      | boolean      |   not null, default false |
| `catering`      | string      |   |
| `website`      | string      |   not null |
| `created_at` | datetime     |   not null|
| `updated_at` | datetime      |   not null|
* index on `[:phone_number, :name], unique: true`


## `ratings/reviews`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `restaurant_id`      | integer     |  not null, indexed, foreign key |
| `user_id` | integer     |   not null, indexed, foreign key|
| `overall` | integer      |   not null |
| `food` | integer      |   not null |
| `service` | integer      |   not null |
| `ambiance` | integer      |   not null |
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
# Postgres Database Schema

## `users`
| column name | data type | details |
|---|---|---|
| `id` | bigint | not null, primary_key |
| `username`  | string |  not null, indexed, unique |
| `email` |  string  | not null, indexed, unique  |
| `password_digest` |  string | not null |
| `session_token` |  string |  not null, indexed, unique |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |
* index on `username, unique true`
* index on `email, unique true`
* index on `session_token, unique true`
* `has many pins`
* `has many boards`
* `has many follows`

## `pins`
| column name | data type | details |
|---|---|---|
| `id`|  bigint |not null, primary_key   |
| `user_id` | integer |not null, foreign_key, indexed |
| `caption`  | string  |  |
| `title`  |  string |not null   |
| `link` | string |  |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |
* index on `user_id`
* `user_id` references `users`
* belongs_to `user`

## `boards`
|  column name | data type  | details  |
|---|---|---|
| `id` | bigint  | not null, primary_key  |
|  `name` | string  | not null  |
|  `user_id` | integer  | not null, foreign_key, indexed|
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |
* index on `user_id`
* `user_id` references `users`
* belongs_to `user`

## `pin_boards`
| column name  | data type  | details  |
|---|---|---|
| `id` |  bigint | not null, primary_key  |
| `pin_id`  |  integer |not null, foreign_key, indexed, unique |
|  `board_id` | integer  |not null, foreign_key, indexed  |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |
* `pin_id` references `pins`
* `board_id` references `boards`
* index on `[:pin_id, :board_id], unique: true`


## `follows`
| column name  | data type  | details  |
|---|---|---|
| `id` |  bigint | not null, primary_key  |
| `user_id_follower`  |  string |not null, foreign_key, indexed |
|  `user_id_followee` | string  |not null, foreign_key, indexed  |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null |
* index on `[:user_id_follower, :user_id_followee], unique: true`
* `user_id_follower` references `users`
* `user_id_followee` references `users`
* belongs to `users`

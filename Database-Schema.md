## `users`
| column_name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `age`             | integer   | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `albums`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `description`| string    |                                |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id, unique: true`

## `photos`
| column_name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `title`         | string    | not null                       |
| `author_id`     | integer   | not null, indexed, foreign key |
| `views`         | integer   | not null                       |
| `faves_num`     | integer   | not null                       |
| `description`   | string    |                                |
| `tags`          | string    |                                |
| `people`        | string    |                                |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* `author_id` references `users`
* index on `author_id, unique: true`

## `faves`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `photo_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `photo_id` references `photos`
* index on `photo_id, unique: true`

## `comments`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `photo_id`   | integer   | not null, indexed, foreign key |
| `body`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `photo_id` references `photos`
* index on `[:photo_id, :user_id], unique: true`

#### Note: Was going to add a table for followings and followers, but was not totally sure.
#### Also was not sure about adding a foreign key in photos for albums cause a photo does not need to be in an album. Albums though have many photos. Also was thinking of adding a Groups table, but didn't wanna get too complicated.
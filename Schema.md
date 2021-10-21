# Postgres Database Schema

### `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* indexed on `username, unique: true`
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`

// Index on foreign keys and columns that you will frequently search by

### `videos`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed, limit: 70   |
| `description` | text      | not null, limit: 1000          |
| `uploader_id` | integer   | not null, indexed, foreign key |
| `channel_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id`
* `uploader_id` references `users`
* index on `channel_id`
* `channel_id` references `channels`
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
| `duration`    | float     | not null                       |
| `description` | text      | not null, limit: 1000          |
| `uploader_id` | integer   | not null, indexed, foreign key |
| `channel_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `uploader_id`
* `uploader_id` references `users`
* index on `channel_id`
* `channel_id` references `channels`

### `channels`

| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | integer   | not null, primary key                  |
| `name`       | string    | not null, indexed, unique, limit: 20   |
| `about`      | text      | not null, limit: 1000                  |
| `creator_id` | integer   | not null, indexed, foreign key         |
| `created_at` | datetime  | not null                               |
| `updated_at` | datetime  | not null                               |

* index on `name, unique: true`
* index on `creator_id`
* `creator_id` references `users`

### `subscriptions`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `subscriber_ id` | integer   | not null, indexed, foreign_key |
| `channel_id`     | integer   | not null, indexed, foreign_key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `subscriber_id`
* `subscriber_id` references `users`
* index on `channel_id`
* `channel_id` references `channels`

### `comments`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null, limit: 10000         |
| `commenter_id`      | integer   | not null, indexed, foreign_key |
| `video_id`          | integer   | not null, indexed, foreign_key |
| `parent_comment_id` | integer   | indexed, foreign_key           |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* index on `commenter_id`
* `commenter_id` references `users`
* index on `video_id`
* `video_id` references `videos`
* index on `parent_comment_id`
* `parent_comment_id` references `comments`

### `likes`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `liker_id`   | integer   | not null, indexed, foreign_key |
| `video_id`   | integer   | not null, indexed, foreign_key |
| `comment_id` | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `liker_id`
* `liker_id` references `users`
* index on `video_id`
* `video_id` references `videos`
* index on `comment_id`
* `comment_id` references `comments`

### `dislikes`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `disliker_id`| integer   | not null, indexed, foreign_key |
| `video_id`   | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `disliker_id`
* `disliker_id` references `users`
* index on `video_id`
* `video_id` references `videos`
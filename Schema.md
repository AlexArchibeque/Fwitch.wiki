## `users`

| `column name`     |`data type`| `details`                 |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `channels`

| `column name` | `data type` | `details`                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| image_url   | string    |                                |
| creator_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- index on `name, unique:true`
- `creator_id` references `users`

## `follows`

| `column name` | `data type` | `details`                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| channel_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- `user_id` references `users`
- `channel_id` references `channels`
- index on `[:user_id, :channel_id]`

## `videos`

| `column name` | `data type` | `details`                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- `author_id` references `users`
- index on `author_id`

## `messages`
| `column name`         | `data type` | `details`                        |
|---------------------|-----------|--------------------------------|
| id                  | integer   | not null, primary key          |
| message             | text      | not null                       |
| sent_chatter_id     | integer   | not null, indexed, foreign key |
| received_chatter_id | integer   | not null, indexed, foreign key |
| created_at          | datetime  | not null                       |
| updated_at          | datetime  | not null                       |

- `sent_chatter_id` references `users`
- `received_chatter_id` references `users`


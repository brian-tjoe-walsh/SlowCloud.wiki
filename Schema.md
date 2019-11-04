## Database Schema

### `users`

| `column name`     | `datatype` | `details`                 |
|-------------------|------------|---------------------------|
|        `id`       | integer    | not null, primary key     |
|     `username`    | string     | not null, indexed, unique |
|      `email`      | string     | not null, indexed, unique |
| `password_digest` | string     | not null                  |
|  `session_token`  | string     | not null, indexed, unique |
|    `created_at`   | datetime   | not null                  |
|    `updated_at`   | datetime   | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

### `songs`

| `column name` | `datatype` | `details`                 |
|---------------|------------|---------------------------|
|      `id`     | integer    | not null, primary key     |
|    `title`    | string     | not null, indexed, unique |
|   `user_id`   | string     | not null, indexed, unique, `foreign_key` |
|    `album`    | string     | not null, indexed, unique |
|    `genre`    | string     |                           |
|  `created_at` | datetime   | not null                  |
|  `updated_at` | datetime   | not null                  |

* user_id references users
* index on `user_id`
* index on `title`

### `comments`

| `column name` | `datatype` | `details`             |
|---------------|------------|-----------------------|
|      `id`     | integer    | not null, primary key |
|   `user_id`   | string     | not null, `foreign_key`              |
|  `parent_id`  | integer    | not null, `foreign_key`              |
|     `body`    | text       | not null              |
| `parent_type` | string     | not null              |
|  `created_at` | datetime   | not null              |
|  `updated_at` | datetime   | not null              |

`user_id` references users
`parent_id` can reference the ID of either a song or another comment
`parent_type` can reference either Songs table or Comments table
index on `user_id`
index on `parent_id`
index on `parent_type`

### `likes`

| `column name` | `datatype` | `details`             |
|---------------|------------|-----------------------|
|      `id`     | integer    | not null, primary key |
|   `user_id`   | integer    | not null, `foreign_key`              |
|   `song_id`   | integer    | not null, `foreign_key`              |
|  `created_at` | datetime   | not null              |
|  `updated_at` | datetime   | not null              |

`user_id` references users
`song_id` reference the song being liked
index on `user_id`
index on `song_id`

### `playlists`

| `column name` | `datatype` | `details`             |
|---------------|------------|-----------------------|
|     `id`      | integer    | not null, primary key |
|   `user_id`   | integer    | not null, `foreign_key`              |
|    `title`    | integer    | not null              |
|  `created_at` | datetime   | not null              |
|  `updated_at` | datetime   | not null              |

`user_id` references users
index on `user_id`

### `playlist_songs`

| `column name` | `datatype` | `details`             |
|---------------|------------|-----------------------|
|     `id`      | integer    | not null, primary key |
| `playlist_id` | integer    | not null, `foreign_key`              |
|   `song_id`   | integer    | not null              |
|  `created_at` | datetime   | not null              |
|  `updated_at` | datetime   | not null              |

`playlist_id` references the specific playlist being made
`song_id` references the songs which are added to a playlist
index on `playlist_id`
index on `song_id`


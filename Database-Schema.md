# `Users`
|  **column name**    | **data type** | **details**                 |
|-------------------|-------------|---------------------------|
| `id`              | integer     | primary key, not null     |
| `first_name`      | string      | not null, indexed         |
| `last_name`       | string      | not null, indexed         |
| `email`           | string      | not null, indexed, unique |
| `bio`             | string      |                           |
| `birthday`        | date        |                           |
| `location`        | string      |                           |
| `work`            | string      |                           |
| `school`          | string      |                           |
| `gender`          | string      |                           |
| `birthplace`      | string      |                           |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null, indexed, unique |
| `created_at`      | datetime    | not null                  |
| `update_date`     | datetime    | not null                  |
* index on `first_name`
* index on `last_name`
* index on `session_token`, unique: true
* index on `email`, unique: true


# `Friends`
| **column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `friend_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `update_at`     | datetime      | not null                       |
* `user` referenced by `user_id` has many `friends` referenced by `friend_id`

# `Posts`
| **column name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `body`          | text          | not null              |
| `poster_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null              |
| `update_at`     | datetime      | not null              |
* belongs to a `poster` referenced by `poster_id`

# `Comments`
| **column name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `body`          | text          | not null              |
| `commenter_id`  | integer       | not null, indexed, foreign key |
| `post_id`       | integer       | not null, indexed foreign key |
| `parent_comment_id`   | integer       | indexed foreign key |
| `created_at`    | datetime      | not null              |
| `update_at`     | datetime      | not null              |
* belongs to a `post` referenced by `post_id`
* belongs to a `poster` referenced by `poster_id`
* may belong to a `parent_comment` referenced by `parent_comment_id`


# `Likes`
| **column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `likeable_id`   | integer       | not null, indexed, foreign key |
| `likeable_type` | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `update_at`     | datetime      | not null                       |
* `likeable_id` is a polymorphic association which can reference either the `posts` or `comments`
* `likeable_type` will determine wether the `posts` or `comments` table is referenced
* belongs to a `user` referenced by `user_id`
* index on `likeable_id`
* index on `likeable_type`



# `News Feed`
| **column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `post_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `update_at`     | datetime      | not null                       |
* belongs to a `user` referenced by `user_id`
* has many `posts` referenced by `post_id`
* index on `user_id`
* index on `post_id`

# `Friend Requests`
| *column name*  | *data type* | *details*             |
|----------------|-------------|-----------------------|
| `id`           | integer     | not null, primary key |
| `user_id`      | integer     | not null, foreign key |
| `requested_id` | integer     | not null, foreign key |
| `created_at`   | datetime    | not null              |
| `update_at`    | datetime    | not null              |
* `user` referenced by `user_id` has many `requested friendships with other users` referenced  by `requested_id`

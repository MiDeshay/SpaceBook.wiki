# `Users`

|  **column name**    | **data type** | **details**                 |
|-------------------|-------------|---------------------------|
| `id`              | integer     | primary key, not null     |
| `first_name`      | string      | not null, indexed         |
| `last_name`       | string      | not null, indexed         |
| `email`           | string      | not null, unique          |
| `bio`             | string      |                           |
| `birthday`        | date        |                           |
| `location`        | string      |                           |
| `work`            | string      |                           |
| `school`          | string      |                           |
| `gender`          | string      |                           |
| `school`          | string      |                           |
| `birthplace`      | string      |                           |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null, indexed, unique |
| `created_at`      | datetime    | not null                  |
| `update_date`     | datetime    | not null                  |
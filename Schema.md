# Postgres Database Schema
## `users`
|   column name   | data type |                details               |
|:---------------:|:---------:|:------------------------------------:|
|        `id`       |  integer  |         not null, primary key        |
|      `email      `|   string  |       not null, indexed, unique      |
|     `username    `|   string  | not null, indexed, unique, limit: 16 |
| `password_digest `|   string  |               not null               |
|  `session_token  `|   string  |       not null, indexed, unique      |
| `profile_pic_url `|   string  |              allow null              |
|    `created_at   `|  datetime |               not null               |
|    `updated_at   `|  datetime |               not null               |
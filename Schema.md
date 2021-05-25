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

* index on `email, unique: true `
* index on `username, unique: true, limit: 16`
* index on `session_token, unique: true `
* validates presence of `email`, `username`, and `session_token`
* validates uniqueness of `email`, `session_token`, and `username`
* validates a minimum length of 8 characters and allows nil for `password`
* `has_many` owned_servers
* `has_many` channels through owned_servers
* `has_many` messages, dependent: destroy

## `servers`
|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
|       `id`       |  integer  | not null, primary key |
|      `name      `|   string  |   not null, indexed|
| `server_pic_url `|   string  |        default        |
|    `owner_id    `|   integer| not null, indexed, foreign key |
|   `created_at   `|   string  |        not null       |
|   `updated_at   `|   string  |        not null       |

* `owner_id` references `users`
* index on `owner_id`
* index on `name, unique: true`
* validates presence of `name` and `owner_id`
* `has_many` channels
* `has many` memberships, as: joinable, dependent: destroy
* `has_many` members, through memberships

## `channels`
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      `id     `|  integer  |      not null, primary key     |
|     `name`    |   string  |        not null, indexed       |
|    `secret`   |  boolean  |            not null            |
| `owner_id    `| integer   | not null, indexed, foreign key |
|  `server_id  `|   integer| not null, indexed, foreign key |
|  `created_at `|  datetime |            not null            |
|  `updated_at `|  datetime |            not null            |
* index on `name`
* index on `owner_id`
* index on `server_id`
* validates presence of `name`, `secret` `owner_id`, and `server_id`
* belongs_to `user` (`owner_id`)
* belongs_to `server`(`server_id`)
* `has_many` messages
## `messages`
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      `id     `|  integer  | not null, primary key |
|     `body    `|   string  |        not null       |
|  `author_id `|  boolean  |   not null, indexed   |
| `messageable_id` | integer   | not null, indexed     |
| `messageable_type` | integer   | not null        |
|  `created_at `|  datetime |        not null       |
| `updated_at` |  datetime |        not null       |
* index on `author_id`
* index on `messageable_id`
* validates presence of `body`, `author_id`, `messageable_id`, and `messageable_type`
* `belongs_to` user (author_id)
* `belongs_to` channel or `direct_message (messageable_id, polymorphic: true)
## `direct_messages`
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      `id     `|  integer  | not null, primary key |
|  `created_at `|  datetime |        not null       |
|  `updated_at `|  datetime |        not null       |
* `has_many` members (users)
* `has_many` messages
## `memberships`
|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|      `id`      |  integer  | not null, primary key |
| `user_id`      | integer   | not null, indexed, unique     |
| `joinable_id ` | integer   | not null, indexed, unique     |
| `joinable_type` | string    | not null, indexed, unique              |
|  `created_at`  |  datetime |        not null       |
|  `updated_at`  |  datetime |        not null       |
* Join table between users & servers/direct messages (`joinable_id & joinable_type`)
* index on `user_id`
* index on `joinable_id`
* index on `joinable_type`
* validates presence of `user_id`, `joinable_id`, and `joinable_type`
* validates uniqueness of `user_id`, `joinable_id`, and `joinable_type`
* `belongs_to` user (user_id)
* `belongs_to` server
* user `has_many` memberships
* direct_message `has_many` members

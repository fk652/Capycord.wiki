# Postgres Database Schema

## `users`

|     column name     | data type |          details          |
|:-------------------:|:---------:|:-------------------------:|
|         `id`        |   bigint  |   not null, primary key   |
|      `username`     |   string  | not null, indexed, unique |
|       `email`       |   string  | not null, indexed, unique |
|  `password_digest`  |   string  |          not null         |
|   `session_token`   |   string  | not null, indexed, unique |
|   `online_status`   |   string  |          not null         |
| `set_online_status` |   string  |                           |
|     `created_at`    |  datetime |          not null         |
|     `updated_at`    |  datetime |          not null         |
|`profile_picture_url`|   string  |                           |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many servers
* has_many messages
* has_many message_reactions
* has_many chats
* has_many memberships
* has_many friendships
* has_many mentions

## `servers`

|     column name     | data type |        details        |
|:-------------------:|:---------:|:---------------------:|
|       `id`          |   bigint  | not null, primary key |
|      `name`         |   string  |        not null       |
|   `description`     |   string  |        not null       |
|     `owner_id`      |   bigint  | not null, foreign key |
|    `created_at`     |  datetime |        not null       |
|    `updated_at`     |  datetime |        not null       |
|`profile_picture_url`|   string  |                       |
|    `invite_link`    |   string  |    not null, unique   |

* `owner_id` references `users`
* has_many members
* has_many channels
* belongs_to owner
* index on `invite_link`, unique: true

## `channels`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |   bigint  | not null, primary key |
|     `name`    |   string  |        not null       |
| `description` |   string  |        not null       |
|  `creator_id` |   bigint  | not null, foreign key |
|  `server_id`  |   bigint  | not null, foreign key |
|  `socket_id`  |   bigint  | not null, foreign key |
|     `type`    |   string  |        not null       |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |

* `creator_id` references `users`
* `server_id` references `servers`
* `socket_id` references `sockets`
* has_many messages
* has_one socket
* belongs_to server
* belongs_to creator

## `messages`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|   `message`  |   string  |        not null       |
|  `author_id` |   bigint  | not null, foreign key |
|   `chat_id`  |   bigint  | not null, foreign key |
|  `chat_type` |   string  |        not null       |
|   `status`   |   string  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `author_id` references `users`
* `chat_id` references `channels` or `chat`
* has_many reactions
* belongs_to chat
* belongs_to author

## `chats`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
| `socket_id`  |   bigint  | not null, foreign key |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `socket_id` references `sockets`
* has_one socket

## `sockets`

|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
|      `id`      |   bigint  | not null, primary key |
|  `socket_url`  |   string  |    not null, unique   |
|  `created_at`  |  datetime |        not null       |
|  `updated_at`  |  datetime |        not null       |

* belongs_to chat

# Joins Tables

## `memberships`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `chat_id`   |   bigint  | not null, foreign key |
|  `chat_type` |   string  |        not null       |
|  `member_id` |   bigint  | not null, foreign key |
|  `position`  |   string  |        not null       |
|  `nickname`  |   string  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `chat_id` references `servers` or `chats`
* `member_id` references `users`

## `friends`

|  column name | data type |             details            |
|:------------:|:---------:|:------------------------------:|
|     `id`     |   bigint  |      not null, primary key     |
|   `user1_id` |   bigint  | not null, indexed, foreign key |
|   `user2_id` |   bigint  | not null, indexed, foreign key |
|   `status`   |   string  |            not null            |
| `created_at` |  datetime |            not null            |
| `updated_at` |  datetime |            not null            |

* `user1_id` references `users`
* `user2_id` references `users`
* index on [:user1_id, :user2_id], unique: true

## `invites`
|   column name  | data type |             details           |
|:--------------:|:---------:|:-----------------------------:|
|      `id`      |   bigint  |     not null, primary key     |
| `from_user_id` |    ???    | not null, unique, foreign key |
|  `to_user_id`  |   bigint  |     not null, foreign key     |
|   `server_id`  |   string  |     not null, foreign key     |
|    `status`    |   string  |            not null           |
|  `created_at`  |  datetime |            not null           |
|  `updated_at`  |  datetime |            not null           |

* `from_user_id` references `users`
* `to_user_id` references `users`
* `server_id` references `servers`

## `last_seen_messages` (might become a column in memberships, using updated_at)

|  column name | data type |             details           |
|:------------:|:---------:|:-----------------------------:|
|     `id`     |   bigint  |     not null, primary key     |
|   `user_id`  |    ???    | not null, unique, foreign key |
|   `chat_id`  |   string  |     not null, foreign key     |
|  `chat_type` |   string  |            not null           |
| `created_at` |  datetime |            not null           |
| `updated_at` |  datetime |            not null           |

* `user_id` references `users`
* `chat_id` references `chats` or `channels`
* `updated_at` used as last seen datetime

## `mention_notifications` (might replace last seen messages)
|  column name | data type |             details           |
|:------------:|:---------:|:-----------------------------:|
|     `id`     |   bigint  |     not null, primary key     |
|   `user_id`  |   bigint  |     not null, foreign key     |
| `message_id` |   bigint  |     not null, foreign key     |
| `read_status`|  boolean  |            not null           |
| `created_at` |  datetime |            not null           |
| `updated_at` |  datetime |            not null           |

* `user_id` references `users`
* `message_id` references `messages`

# Bonus

## `custom_emotes`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `emote_url` |   string  |        not null       |
|  `server_id` |   bigint  | not null, foreign key |
| `creator_id` |   bigint  | not null, foreign key |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `server_id` references `servers`
* `creator_id` references `users`

## `message_reactions` 

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|    `emote`   |   string  |        not null       |
| `message_id` |   bigint  |        not null       |
| `reactor_id` |   bigint  | not null, foreign key |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `message_id` references `messages`
* `reactor_id` references `users`
* belongs_to message
* belongs_to reactor
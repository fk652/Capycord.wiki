# Postgres Database Schema

## `users`

|     column name     | data type |          details          |
|:-------------------:|:---------:|:-------------------------:|
|         `id`        |   bigint  |   not null, primary key   |
|      `username`     |   string  | not null, indexed, unique |
|       `email`       |   string  | not null, indexed, unique |
|  `password_digest`  |   string  |          not null         |
|   `session_token`   |   string  | not null, indexed, unique |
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
* has_many direct_messages
* has_many direct_messages
* belongs_to server

## `servers`

|     column name     | data type |        details        |
|:-------------------:|:---------:|:---------------------:|
|       `id`          |   bigint  | not null, primary key |
|      `name`         |   string  |        not null       |
|   `description`     |   string  |        not null       |
|     `owner_id`      |   bigint  |        not null       |
|    `created_at`     |  datetime |        not null       |
|    `updated_at`     |  datetime |        not null       |
|`profile_picture_url`|   string  |                       |

* `owner_id` references `users`
* has_many members
* has_many moderators
* has_many channels
* belongs_to owner

## `channels`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |   bigint  | not null, primary key |
|     `name`    |   string  |        not null       |
| `description` |   string  |        not null       |
|  `creator_id` |   bigint  |        not null       |
|  `server_id`  |   bigint  |        not null       |
|     `type`    |   string  |        not null       |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |

* `creator_id` references `users`
* `server_id` references `servers`
* has_many messages
* has_one socket
* belongs_to server
* belongs_to creator

## `messages`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|    `name`    |   string  |        not null       |
|   `message`  |   string  |        not null       |
|  `author_id` |   bigint  |        not null       |
| `channel_id` |   bigint  |        not null       |
|   `status`   |   string  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `author_id` references `users`
* `channel_id` references `channels`
* has_many reactions
* belongs_to channel
* belongs_to author

## `server_managers`

|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
|      `id`      |   bigint  | not null, primary key |
|   `server_id`  |   bigint  |        not null       |
| `moderator_id` |   bigint  |        not null       |
|   `position`   |   string  |        not null       |
|  `created_at`  |  datetime |        not null       |
|  `updated_at`  |  datetime |        not null       |

* `server_id` references `servers`
* `moderator_id` references `users`

## `server_members`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `server_id` |   bigint  |        not null       |
|  `member_id` |   bigint  |        not null       |
|   `status`   |   string  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `server_id` references `servers`
* `member_id` references `users`

## `friends`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|   `user1_id` |   bigint  |   not null, indexed   |
|   `user2_id` |   bigint  |   not null, indexed   |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `user1_id` references `users`
* `user2_id` references `users`
* index on [:user1_id, :user2_id], unique: true

## `direct_chats` (might become a column of server/channel - type: direct)

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `user1_id`  |   bigint  |   not null, indexed   |
|  `user2_id`  |   bigint  |   not null, indexed   |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `user1_id` references `users`
* `user2_id` references `users`
* index on [:user1_id, :user2_id], unique: true
* has_one socket

## `direct_chat_messages` (might become a column of messages - type: direct)

|    column name   | data type |        details        |
|:----------------:|:---------:|:---------------------:|
|       `id`       |   bigint  | not null, primary key |
| `direct_chat_id` |   bigint  |        not null       |
|    `author_id`   |   bigint  |        not null       |
|     `message`    |   string  |        not null       |
|   `created_at`   |  datetime |        not null       |
|   `updated_at`   |  datetime |        not null       |

* `direct_chat_id` references `direct_chats`
* `author_id` references `users`

## `sockets`

|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
|      `id`      |   bigint  | not null, primary key |
|    `socket`    |    ???    |    not null, unique   |
|    `chat_id`   |   bigint  |        not null       |
| `chat_id_type` |   string  |        not null       |
|  `created_at`  |  datetime |        not null       |
|  `updated_at`  |  datetime |        not null       |

* `chat_id` references `direct_chats` or `channels`

## `invites`

## `last_seen_messages`

# Bonus

## `custom_emotes`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `emote_url` |   string  |        not null       |
|  `server_id` |   bigint  |        not null       |
| `creator_id` |   bigint  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

## `message_reactions` 

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|    `emote`   |   string  |        not null       |
| `message_id` |   bigint  |        not null       |
| `reactor_id` |   bigint  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `message_id` references `messages`
* `reactor_id` references `users`
* belongs_to message
* belongs_to reactor
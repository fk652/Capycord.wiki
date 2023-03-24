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

## `servers`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |   bigint  | not null, primary key |
|     `name`    |   string  |        not null       |
| `description` |   string  |        not null       |
|   `owner_id`  |   bigint  |        not null       |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |

## `channels`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |   bigint  | not null, primary key |
|     `name`    |   string  |        not null       |
| `description` |   string  |        not null       |
|  `creator_id` |   bigint  |        not null       |
|  `server_id`  |   bigint  |        not null       |
|     `type`    |   string  |        not null       |
|    `socket`   |    ???    |        not null       |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |

## `messages`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|    `name`    |   string  |        not null       |
|   `message`  |   string  |        not null       |
| `creator_id` |   bigint  |        not null       |
| `channel_id` |   bigint  |        not null       |
|   `status`   |   string  |        not null       |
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

## `server_managers`

|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
|      `id`      |   bigint  | not null, primary key |
|   `server_id`  |   bigint  |        not null       |
| `moderator_id` |   bigint  |        not null       |
|   `position`   |   string  |        not null       |
|  `created_at`  |  datetime |        not null       |
|  `updated_at`  |  datetime |        not null       |

## `server_members`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `server_id` |   bigint  |        not null       |
|  `member_id` |   bigint  |        not null       |
|   `status`   |   string  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

## `friends`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|   `user_id`  |   bigint  |        not null       |
|  `friend_id` |   bigint  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

## `direct_chats` (might become a column of server/channel - type: direct)

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `user1_id`  |   bigint  |   not null, indexed   |
|  `user2_id`  |   bigint  |   not null, indexed   |
|   `socket`   |    ???    |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

## `direct_chat_messages` (might become a column of messages - type: direct)

|    column name   | data type |        details        |
|:----------------:|:---------:|:---------------------:|
|       `id`       |   bigint  | not null, primary key |
| `direct_chat_id` |   bigint  |        not null       |
|    `author_id`   |   bigint  |        not null       |
|     `message`    |   string  |        not null       |
|   `created_at`   |  datetime |        not null       |
|   `updated_at`   |  datetime |        not null       |

## `custom_emotes` (bonus)

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `emote_url` |   string  |        not null       |
|  `server_id` |   bigint  |        not null       |
| `creator_id` |   bigint  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |
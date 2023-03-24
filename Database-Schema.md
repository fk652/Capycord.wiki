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

## `direct_chats` (might be a different type of server/channel - type: direct)

## `direct_chat_members` (might be a different type of server members - type: direct)

## `direct_chat_messages` (might be a different type of messages - type: direct)

## `action cable sockets` (might be a column of socket ids/links in channels and direct message chats)

## `custom_emotes` (bonus)

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `emote_url` |   string  |        not null       |
|  `server_id` |   bigint  |        not null       |
| `creator_id` |   bigint  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |
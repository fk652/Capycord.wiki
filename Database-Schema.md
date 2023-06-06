# Postgres Database Schema

## `users`

|     column name     | data type |          details          |
|:-------------------:|:---------:|:-------------------------:|
|         `id`        |   bigint  |   not null, primary key   |
|      `username`     |   string  | not null, indexed, unique |
|       `email`       |   string  | not null, indexed, unique |
|  `password_digest`  |   string  |          not null         |
|   `session_token`   |   string  | not null, indexed, unique |
|   `online_status`   |   string  | not null, default: "Offline" |
| `set_online_status` |   string  | not null, default: "Online"  |
| `custom_status`     |   string  | not null, default: ""     |
|`profile_picture_url`|   string  | not null, default: ""     |
|     `created_at`    |  datetime |          not null         |
|     `updated_at`    |  datetime |          not null         |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many servers
* has_many messages
* has_many message_reactions
* has_many chats
* has_many memberships
* has_many friendships1
* has_many friendships2
* has_many sent_friend_requests
* has_many received_friend_requests
* has_many friends1, through: friendships1
* has_many friends2, through: friendships2
* has_many friend_requesters, through: received_friend_requests
* has_many requested_friends, through: sent_friend_requests
* has_many server_memberships, through: memberships
* has_many channel_memberships, through: server_memberships

## `servers`

|     column name     | data type |        details        |
|:-------------------:|:---------:|:---------------------:|
|       `id`          |   bigint  | not null, primary key |
|      `name`         |   string  |        not null       |
|     `owner_id`      |   bigint  | not null, foreign key |
|     `picture_url`   |   string  |                       |
|    `invite_link`    |   string  |not null, indexed, unique|
| `first_channel_id`  |  bigint   |                       |
|    `created_at`     |  datetime |        not null       |
|    `updated_at`     |  datetime |        not null       |

* `owner_id` references `users`
* index on `invite_link`, unique: true
* has_many memberships
* has_many channels
* has_many messages, through: channels
* has_many members, through: memberships
* belongs_to owner

## `channels`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |   bigint  | not null, primary key |
|     `name`    |   string  |        not null       |
| `description` |   string  |        not null       |
|  `server_id`  |   bigint  | not null, foreign key |
| `channel_type`|   string  |        not null       |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |

* `creator_id` references `users`
* `server_id` references `servers`
* has_many messages
* belongs_to server

## `messages`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|   `body`     |   string  |        not null       |
|  `author_id` |   bigint  | not null, foreign key |
|`channel_id`  |   bigint  | not null, foreign key |
|   `status`   |   string  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* `author_id` references `users`
* `channel_id` references `channels`
* belongs_to channel
* belongs_to author

# Joins Tables

## `memberships`

|  column name | data type |        details        |
|:------------:|:---------:|:---------------------:|
|     `id`     |   bigint  | not null, primary key |
|  `server_id` |   bigint  | not null, indexed, foreign key |
|  `member_id` |   bigint  | not null, indexed, foreign key |
|  `position`  |   string  |        not null       |
|  `nickname`  |   string  |        not null       |
| `created_at` |  datetime |        not null       |
| `updated_at` |  datetime |        not null       |

* index on [`server_id`, `member_id`], unique: true
* `chat_id` references `servers` or `chats`
* `member_id` references `users`
* belongs_to member
* belongs_to server

## `friends`

|  column name | data type |             details            |
|:------------:|:---------:|:------------------------------:|
|     `id`     |   bigint  |      not null, primary key     |
|   `user1_id` |   bigint  | not null, indexed, foreign key |
|   `user2_id` |   bigint  | not null, indexed, foreign key |
| `created_at` |  datetime |            not null            |
| `updated_at` |  datetime |            not null            |

* `user1_id` references `users`
* `user2_id` references `users`
* index on [:user1_id, :user2_id], unique: true
* belongs_to user1
* belongs_to user2

## `friend_requests`
|   column name  | data type |             details           |
|:--------------:|:---------:|:-----------------------------:|
|      `id`      |   bigint  |     not null, primary key     |
| `sender_id`    |   bigint  |     not null, foreign key     |
|  `receiver_id` |   bigint  |     not null, foreign key     |
|    `status`    |   string  |            not null           |
|  `created_at`  |  datetime |            not null           |
|  `updated_at`  |  datetime |            not null           |

* `sender_id` references `users`
* `receiver_id` references `users`
* belongs_to sender
* belongs_to receiver
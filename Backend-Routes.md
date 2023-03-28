# Backend Routes

## HTML

## API Endpoints

### `users`

* `POST /api/users` - sign up
* `GET /api/users/:id` - look up the profile information, memberships, and friendships of a user (useful for mutual servers and friendships)

### `session`

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`

* `POST /api/servers` - create a new server
* `GET /api/servers/:id` - get information, channels, sockets, members, and messages for a server
* `PUT /api/servers/:id` - update information of a server (e.g description or profile image)
* `DELETE /api/servers/:id` - delete a server

### `channels`

* `POST /api/channels` - create a channel for a server
* `DELETE /api/channels/:id` - delete a channel for a server
* `PUT /api/channels/:id` - update the information of a channel (e.g description or name)

### `messages`

* `POST /api/messages` - create a new message
* `DELETE /api/messages/:id` - delete a message
* `PUT /api/messages/:id` - editing a message

### `chats`

* `POST /api/chats` - create a new chat
* `GET /api/chats/:id` - get information, messages, socket for a chat
* `DELETE /api/chats/:id` - delete a chat

### `invites`

for current user, GET to api/users/:id gives more information such as last seen messages for each channel/chat
chat_id and chat_type given internally when submitting a new message from a channel or chat
server_id given internally when submitting the channel form from a server
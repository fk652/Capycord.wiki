# Backend Routes

## HTML

* `GET /` - StaticPagesController#FrontendIndex

## API Endpoints

### `users`

* `GET /api/users/:id` - see a user's profile
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update a user's profile

### `session`

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`

* `GET /api/servers` - get all servers that current user is a member of
* `POST /api/servers` - create a new server
* `PATCH /api/servers/:id` - update server's information (e.g name)
* `DELETE /api/servers/:id` - delete a server

### `channels`

* `GET /api/servers/:server_id/channels` - get all channels of a server
* `POST /api/channels` - create a channel
* `PATCH /api/channels/:id` - update channel's information (e.g name)
* `DELETE /api/channels/:id` - delete a channel

### `messages`

* `GET /api/channels/:channel_id/messages` - get all messages of a channel
* `POST /api/messages` - create a new message
* `PATCH /api/messages/:id` - editing a message
* `DELETE /api/messages/:id` - delete a message

### `memberships`

* `GET /api/servers/:server_id/members` - get all members of a server
* `POST /api/memberships` - create a new membership (e.g joining a server)
* `DELETE /api/memberships/:id` - delete a membership

### `friends`

* `GET /api/friends` - get all friends for current user
* `DELETE /api/friends/:id` - delete a friendship

### `friend_requests`

* `GET /api/friend_requests` - get all sent and incoming friend requests for current user
* `POST /api/friend_requests` - send a new friend request
* `PATCH /api/friend_requests/:id` - update status of an incoming friend request (e.g accept or ignored)
* `DELETE /api/friend_requests/:id` - cancel a sent friend request
# Backend Routes

## HTML

* `GET /` - StaticPagesController#FrontendIndex

## API Endpoints

### `users`

* `POST /api/users` - sign up
* `GET /api/users/:id` - see a user's profile
* `PATCH /api/users/:id` - update a user's profile

### `session`

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`

* `GET /api/servers` - get all servers information that current user is a member of
* `POST /api/servers` - create a new server
* `PATCH /api/servers/:id` - update server's information (e.g description, name, or profile image)
* `DELETE /api/servers/:id` - delete a server

### `channels`

* `GET /api/servers/:server_id/channels` - get all channels information of a server
* `POST /api/channels` - create a channel
* `DELETE /api/channels/:id` - delete a channel
* `PATCH /api/channels/:id` - update the information of a channel (e.g description or name)

### `messages`

* `GET /api/channels/:channel_id/messages` - get all messages of a channel
* `POST /api/messages` - create a new message
* `DELETE /api/messages/:id` - delete a message
* `PUT /api/messages/:id` - editing a message

### `memberships`

* `GET /api/servers/:server_id/members` - get all members of a server
* `POST /api/memberships` - create a new membership
* `DELETE /api/memberships/:id` - delete a membership
* `PUT /api/memberships/:id` - editing a membership (e.g position)

### `friends`

* `GET /api/friends` - get all friends
* `DELETE /api/friends/:id` - delete a friendship

### `friend_requests`

* `GET /api/friend_requests` - get all sent and incoming friend requests for current user
* `POST /api/friend_requests` - send a new friend request
* `DELETE /api/friend_requests/:id` - cancel a sent friend request
* `PUT /api/friend_requests/:id` - update status of a friend request (e.g accept or ignored)
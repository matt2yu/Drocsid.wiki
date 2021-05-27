# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - new user sign up
* `GET /api/users/:current_user_id` - returns the current user show page
* `GET /api/servers/:server_id/users` - returns server member side bar (displays members in server)
* `GET /api/direct_messages/:direct_message_id/users` - returns direct message member side bar (displays members in direct message)
* `PATCH /api/users/:id` - edits email, username, and profile picture for current user

### `messages`
* `POST /api/messages` - posts a new message
* `PATCH /api/messages/:id` - edits an existing message
* `DELETE /api/messages/:id` - deletes an existing message
* `GET /api/channels/:channel_id/messages` - returns all messages in a channel
* `GET /api/direct_messages/:direct_message_id/messages` - returns all direct messages

### `servers`
* `POST /api/servers` - creates a server
* `PATCH /api/servers/:id` - edits a server
* `DELETE /api/servers/:server_id` - delete a server (current_user.id == owner.id)
* `GET /api/servers/:server_id` - returns a server
* `GET /api/servers` - returns list of all servers
* `GET /api/users/:user_id/servers` - returns server sidebar (list of all servers user is a member of)

### `channels`
* `POST /api/servers/:server_id/channels` - creates a new channel
* `PATCH /api/channels/:id`- edits an existing channel
* `DELETE /api/channels/:id` - deletes an existing channel
* `GET /api/servers/:server_id/channels` - returns list of all channels

### `direct_messages`
* `POST /api/direct_messages` - creates a new direct message
* `GET /api/users/:user_id/direct_messages` - returns all direct messages current user is a part of

### `memberships`
* `POST /api/servers/:server_id/memberships` - adds current user as a member of the current server
* `POST /api/direct_messages/:direct_message_id/memberships` - adds user to direct message
* `DELETE /api/servers/:server_id/memberships/:id` - deletes a user's membership to server or direct message

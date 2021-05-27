# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - new user sign up
* `GET /api/users/:current_user_id` - returns the current user show page
* `GET /api/servers/:server_id/users` - returns server member side bar (displays members in server)
* `GET /api/direct_messages/:direct_message_id/users` - returns direct message member side bar (displays members in direct message)
* `PATCH /api/users/:id` - edit email, username, and profile picture for current user

### `messages`
* `POST /api/messages` - post a new message
* `PATCH /api/messages/:id` - edits an existing message
* `DELETE /api/messages/:id` - deletes an existing message
* `GET /api/channels/:channel_id/messages` - returns all messages in a channel
* `GET /api/direct_messages/:direct_message_id/messages` - returns all direct messages

### `servers`

### `channels`

### `direct_messages`

### `memberships`
* `POST /api/servers/:server_id/memberships` - adds current user as a member of the current server
* `POST /api/direct_messages/:direct_message_id/memberships` - adds user to direct message
* `DELETE /api/servers/:server_id/memberships/:id` - deletes a user's membership to server or direct message

## HTML
  * `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
  * `GET /api/users/:id` - returns a user's information
  * `POST /api/users` - sign up
### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out  
### `servers`
  * `GET /api/servers` - returns relevant servers (filtered by `params`)
  * `GET /api/servers/:id` - returns a server
  * `POST /api/servers` - creates a server
  * `PATCH /api/servers/:id` - edits a server
  * `DELETE /api/servers/:id` - removes a server
### `channels`
  * `GET /api/channels/:id` - returns a channel
  * `GET /api/servers/:id/channels` - returns a server's channels 
  * `GET /api/servers/:id/channels/:id` - returns a channel
  * `POST /api/servers/:id/channels` - creates a channel
  * `PATCH /api/servers/:id/channels/:id` - edits a channel
  * `DELETE /api/servers/:id/channels/:id` - removes a channel
### `channel_messages`
  * `GET /api/channels/:id/channel_messages` - return's a channel's messages
  * `POST /api/channels/:id/channel_messages` - creates a channel_message
### `direct_messages`
  * `GET /api/users/:id`/direct_messages` - return's a user's direct_messages
  * `POST /api/users/:id`/direct_messages` - creates a user's direct_messages

Note: `channel_messages` will store messages in each `channel` and `direct_messages` will store direct messages for each `user`


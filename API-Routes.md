
# User Auth
#### ``GET /auth``
  * authenticates user
### ``POST /auth/login``
  * Logs a user in
### ``GET /auth/logout``
  * Logs a user out
### ``POST /auth/signup``
  * Creates a new user and logs them in
### ``GET /auth/unauthorized``
  * Returns unauthorized JSON when flask-login authentication fails

# Users
### ``GET /users``
  * Returns a list of all signed-up users
### ``GET /users/:userId``
  * Returns a single user with userId
### ``GET /users/:userId/servers``
  * Returns a list of all servers that user with userId is a member of

# Servers
### ``GET /servers``
  * Returns a list of all servers
### ``POST /servers``
  * Creates a new server 
### ``PUT /servers/:serverId``
  * Updates the server with serverId
### ``Delete /servers/:serverId``
  * Deletes the server with serverId
### ``POST /servers/:serverId/join``
  * Adds the server with serverId to the currently logged in user's servers_joined list
### ``POST /servers/:serverID/leave``
  * Removes the server with serverId from the currently logged in user's servers_joined list

# Channels
### ``GET /channels/:serverId``
  * Returns a list of all channels belonging to the server with serverId
### ``POST /channels/:serverId``
  * Creates a new channel within the server with serverId
### ``PUT /channels/:serverId/:channelId``
  * Updates the channel with channelId
### ``DELETE /channels/:serverId/:channelId``
  * Deletes the channel with channelId

# Direct Messages and Live Chats
### ``GET /chat/live-chat/:channelId``
  * Returns all the live chat messages within the channel with channelId
### ``POST /chat/live-chat/``
  * Creates/Saves a live chat message that the logged in user sent
### ``GET /chat/dms/:userId``
  * Returns all the direct messages sent by user with userId
### ``POST /chat/dms``
  * Creates/Saves a direct message that the logged in user sent


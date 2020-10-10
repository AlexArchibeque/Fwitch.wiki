# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### Users
* GET /api/users/:id - retrieve information of a user
* GET /api/users/:user_id/videos/:video_id - returns specific video from a user
* GET /api/users/:user_id/videos - Returns all videos from a user
* POST /api/users - new user sign up


### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Channels
* GET /api/channels - retrieve list of channels


### Follows
* GET /api/follows/:user_id - Receive list of channels followed

### Messages
* GET /api/messages/:user_id - Receive messages sent to user or from user
* POST /api/messages/ - Add message with a different user
* DELETE /api/messages/ - Delete message sent to a user
* PATCH /api/messages/:id - Edit a message

### Videos

* POST /api/videos/ - adds video to current users videos catalog
* PATCH /api/videos/:id - edit a video
* DELETE /api/videos/:id - remove a video
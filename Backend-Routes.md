# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### Users
* GET /api/users/:id - retrieve information of a user
* POST /api/users - new user sign up

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Channels

### Follows

### Videos
* GET /api/videos/:user_id/:video_id - returns specific video from a user
* GET /api/videos/:user_id - Returns all videos from a user
* POST /api/videos/ - adds video to current users videos catalog
* PATCH /api/videos/:id - edit a video
* DELETE /api/videos/:id - remove a video
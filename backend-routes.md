# Backend routes
## API Endpoints

### `users`
* `GET /api/users` - returns a users profile, along with their associated pins and boards
* `POST /api/users` - sign up
### `session`
* `GET /api/session` - restore session
* `POST /api/session` - create new session (login)
* `DELETE /api/session` - delete session (logout)
### `pins`
* `GET /api/pins` - retrieve all pins
* `GET /api/pins/:id` - retrieve a specific pin
* `POST /api/pins` - create a pin
* `PATCH /api/pins/:id` - edit a pin
* `DELETE /api/pins/:id` - delete a pin
### `boards`
* `GET /api/boards` - retrieve all boards
* `GET /api/boards/:id` - retrieve a specific board
* `POST /api/boards` - create a new board
* `PATCH /api/boards/:id` - edit an existing board
* `DELETE /api/boards/:id` - delete a board
### `follows`
* `POST api/follows` - follow a user
* `DELETE api/follows/:id` - unfollows a user
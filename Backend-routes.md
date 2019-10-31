# Backend Routes

## HTML
 * `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
 * `GET /api/users` - returns the user information
 * `POST /api/users` - sign up

### `session`
 * `POST /api/session` - log in
 * `DELETE /api/session` - log out

### `albums`
 * `GET /api/albums` - returns relevant albums
 * `GET /api/albums/:id` - returns an album
 * `POST /api/albums` - creates an album
 * `PATCH /api/albums/:id` - edit an album
 * `DELETE /api/albums/:id` - remove an album

### `photos`
 * `GET /api/photos` - returns relevant photos
 * `GET /api/photos` - returns a photo
 * `POST /api/photos` - creates a photo
 * `PATCH /api/photos/:id` - edit a photo
 * `DELETE /api/photos/:id` - remove a photo


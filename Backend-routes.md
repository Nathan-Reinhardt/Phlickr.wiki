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

 * `GET /api/users/users_id/albums` - returns relevant albums
 * `GET /api/users/users_id/"come back"albums/:id` - returns an album
 * `POST /api/users/albums` - creates an album
 * `PATCH /api/users/albums/:id` - edit an album
 * `DELETE /api/albums/:id` - remove an album

### `photos`
 * `GET /api/photos` - returns relevant photos
 * `GET /api/photos` - returns a photo
 * `POST /api/photos` - creates a photo
 * `PATCH /api/photos/:id` - edit a photo
 * `DELETE /api/photos/:id` - remove a photo

### `faves`
 * `GET /api/users/:users_id/faves` - all favorites
 * `POST /api/users/:users_id/faves` - favorite a photo
 * `DELETE /api/users/:users_id/faves/:faves_id` - unfavorite a photo

### `comments`
 * `GET /api/photos/:photo_id/comments` 
   - returns all relevant comments

 * `POST /api/photos/:photo_id/comments` - creates a comment
 * `PATCH /api/photos/:photo_id/comments/comments:id`
   - edit a comment

 * `DELETE /api/photos/:photo_id/comments/comments:id`
   - remove a comment

### `tags`
 * `GET /api/photos/:photo_id/tags` 
   - returns all relevant tags

 * `POST /api/photos/:photo_id/tags` - create new tags
 * `PATCH /api/photos/:photo_id/tags/tags:id` - edit tags
 * `DELETE /api/photos/:photo_id/tags/tags:id` - delete tags
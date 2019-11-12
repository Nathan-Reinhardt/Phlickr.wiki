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
#### For Everyone:
 * `GET /api/albums` - returns relevant albums
 * `GET /api/albums/:id` - returns an album

#### For single user:
 * `GET /api/users/users_id/albums` - returns all user's albums
 * `GET /api/users/users_id/albums/album:id` - returns a user's album
 * `POST /api/users/users_id/albums` - creates an album
 * `PATCH /api/users/users_id/albums/:id` - edit an album
 * `DELETE /api/users/users_id/albums/:id` - remove an album

### `photos`
#### For Everyone:
 * `GET /api/photos` - returns relevant photos
 * `GET /api/photos/:id` - returns a photo

#### For single user:
 * `GET /api/users/:users_id/photos` - returns relevant photos
 * `GET /api//users/:users_id/photos/:id` - returns a photo from a user
 * `POST /api/users/:users_id/photos` - creates a photo
 * `PATCH /api/users/:users_id/photos/:id` - edit a photo
 * `DELETE /api/users/:users_id/photos/:id` - remove a photo

### `faves`
 * `GET /api/users/:users_id/faves` - all favorites
 * `POST /api/users/:users_id/faves` - favorite a photo
 * `DELETE /api/users/:users_id/faves/:id` - unfavorite a photo

### `comments`
 * `GET /api/photos/:photo_id/comments` 
   - returns all relevant comments

 * `POST /api/photos/:photo_id/comments` - creates a comment
 * `PATCH /api/photos/:photo_id/comments/:id`
   - edit a comment

 * `DELETE /api/photos/:photo_id/comments/:id`
   - remove a comment

### `tags`
 * `GET /api/photos/:photo_id/tags` 
   - returns all relevant tags

 * `POST /api/photos/:photo_id/tags` - create new tags
 * `PATCH /api/photos/:photo_id/tags/tags:id` - edit tags
 * `DELETE /api/photos/:photo_id/tags/tags:id` - delete tags
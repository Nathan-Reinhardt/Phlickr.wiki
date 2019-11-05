## Frontend Routes

Components are:

* `Root`
   - `App`
      - `NavBar`
      -  Main Component
      - `Footer`

The following routes, defined in `App` will render between `NavBar` and `Footer`
### User Auth
 * `/`
    - `Splash`
 * `/login`
    - `SessionForm`
 * `/signup`
    - `SessionForm`

Note: "Will add delete in here later"

### Photos
 * `/photos`
    - `PhotoIndex`
       - `PhotoIndexItem`
 * `/photos/:id`
    - `PhotoShow`

 * `/users/:userId/photos`
    - `ProfileComponent`
    - `PhotoIndex`
       - `PhotoIndexItem`
 * `/users/:userId/photos/:id`
    - `ProfileComponent`
    - `PhotoShow`
 * `/users/:userId/photos/new`
    - `PhotoForm`
 * `/users/:userId/photos/:id/edit`
    - `PhotoEditForm`

### Albums
* `/albums`
    - `AlbumIndex`
       - `AlbumIndexItem`
 * `/albums/:id`
    - `AlbumShow`

 * `/users/:userId/albums`
    - `ProfileComponent`
    - `AlbumIndex`
       - `AlbumIndexItem`
 * `/users/:userId/albums/:id`
    - `ProfileComponent`
    - `AlbumShow`
 * `/users/:userId/albums/new`
    - `AlbumForm`
 * `/users/:userId/albums/:id/edit`
    - `AlbumEditForm`

### Faves
 * `/users/:userId/faves`
    - `ProfileComponent`
    - `FavesIndex`
       - `FavesIndexItem`
 * `/users/:userId/faves/new`
    - `FavesForm`

### Comments
 * `/photos/:photoId/comments`
    - `PhotoShow`
       - `CommentIndex`
 * `/photos/:photoId/comments/new`
    - `PhotoShow`
       - `CommentForm`
 * `/photos/:photoId/comments/:id/edit`
    - `PhotoShow`
       - `CommentEditForm`

### Tags
 * `/photos/:photoId/tags`
    - `PhotoShow`
       - `TagIndex`
 * `/photos/:photoId/tags/new`
    - `PhotoShow`
       - `TagForm`
 * `/photos/:photoId/tags/:id/edit`
    - `PhotoShow`
       - `TagEditForm`
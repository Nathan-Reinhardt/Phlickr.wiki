## Frontend Routes

Components are:

* `Root`
   - `App`
      - `NavBar`
      - `Profile`
      - `PhotoIndex`
         - `PhotoIndexItem`
            - `CommentIndex`
         - `PhotoShow`
      - `PhotoForm`
      - `AlbumIndex`
         - `AlbumIndexItem`
      - `AlbumForm`
      - `Footer`

The following routes, defined in `App` will render between `NavBar` and `Footer`
###Initial
 * `/`
    - `Splash`
 * `/login`
    - `SessionForm`
 * `/signup`
    - `SessionForm`

###Photos
 * `/photos`
    - `PhotoIndex`
       - `PhotoIndexItem`
 * `/users/:userId`
    - `ProfileComponent`
    - `PhotoIndex`
       - `PhotoIndexItem`
 * `/photos/new`
    - `PhotoForm`
 * `/photos/:photoId`
    - `PhotoShow`
 * `/photos/:photoId/edit`
    - `PhotoForm`

###Albums
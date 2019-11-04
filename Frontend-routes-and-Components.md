## Frontend Routes

Components are:

* `Root`
   - `App`
      - `NavBar`
      - `Profile`
      - `PhotoIndex`
         - `PhotoIndexItem`
            - `CommentIndex`
      - `PhotoForm`
      - `AlbumIndex`
         - `AlbumIndexItem`
      - `AlbumForm`
      - `Footer`

The following routes, defined in `App` will render between `NavBar` and `Footer`

 * `/`
    - `Splash`
 * `/login`
    - `SessionForm`
 * `/signup`
    - `SessionForm`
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
    - 
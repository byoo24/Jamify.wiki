# Frontend Routes

Out components are organized as follows:
+ Root
  - App
      * `Landing Page` (separate from music player)
        + NavBar
        + Home Page or Account View
        + Footer (small description and my info)
      * `Login/Signup` (Layout is different)
        + Normal Login/Signup page (with demo login)
      * `WebPlayer`
        + NavBar (left side)
          - Logo
          - Links (Home, Search, Your Library)
          - Playlists
          - User (username)
        + Player (bottom)
          - Album info (thumbnail, artist name, song name)
          - Player controls
        + (main player components)

Login/Signup routes:
+ /login
  - login form
+ /signup
  - signup form


The following routes, defined in WebPlayer's main components, will render:
+ /browse/:category
  - PlaylistIndex
    * PlaylistItem
+ /playlists/new
  - new playlist form
+ /playlists/:id
  - PlaylistItem
+ /artist/:id
  - AlbumIndex
+ /album/:id
  - AlbumItem
+ /users/:id
  - PlaylistIndex

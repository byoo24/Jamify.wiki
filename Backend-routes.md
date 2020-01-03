# Backend Routes

## HTML

+ GET / StaticPagesController#root


## API Endpoints

**`users`**
+ GET /api/users - returns the user information, playlists info, and user_followings info
+ POST /api/users - sign up

**`session`**
+ POST /api/session - log in
+ DELETE /api/session - log out

**`playlists`**
+ GET /api/users/:user_id/playlists - returns array of playlists
+ GET /api/users/:user_id/playlists/:id - returns a single playlist
+ POST /api/users/:user_id/playlists - creates a new playlist
+ PATCH /api/users/:user_id/playlists/:id - edit a playlist
+ DELETE /api/users/:user_id/playlists/:id - destroys a playlist
+ POST /api/playlists/:id/songs/:id - add a song to playlist
+ DELETE /api/playlists/:id/songs/:id - remove a song from playlist

**`songs`**
+ GET /api/songs/:id - returns a single song


**`artists`**
+ GET /api/artists - return array of artists
+ GET /api/artists/:id - return a single artist


**`albums`**
+ GET /api/albums/:id - returns an album


**`genres`**
+ GET /api/genres/ - return index of genres

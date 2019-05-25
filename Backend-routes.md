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
+ GET /api/playlists - returns array of playlists
+ GET /api/playlists/:id - returns a single playlist
+ POST /api/playlists - creates a new playlist
+ PATCH /api/playlists - edit a playlist
+ DELETE /api/playlists/:id - destroys a playlist
+ POST /api/playlists/:id/songs/:id - add a song to playlist
+ DELETE /api/playlists/:id/songs/:id - remove a song from playlist

**`songs`**
+ GET /api/songs/:id - returns a single song


**`artists`**
+ GET /api/artists - return array of artists
+ GET /api/artists/:id - return a single artist


**`albums`**
+ GET /api/artists/:id/album/ - return array of albums made by an artist


**`genres`**
+ GET /api/genres/ - return index of genres

# Frontend Routes

Our components are organized as follows:
+ Root
  - App
      * `Landing Page` (separate from music player)
        + NavBar
        + Home Page and Account View
        + Footer
      * `Login/Signup` (Layout is different)
        + Login page
        + Signup page
      * `MusicPlayer`
        + NavBar (left side)
          - Logo
          - Links (Home, Search, Your Library)
          - Playlists
          - User (username)
        + Player (bottom)
          - Album info (thumbnail, artist name, song name)
          - Player controls
        + (main player components)

Our frontend routes are organized as follows: (bold takes priority)

### / (landing page)
+ **/**

### signup
+ **/signup**

### login
+ **/login**

### / (home page of music player)
+ **/browse/featured**

### /browse/:category
+ **/browse/featured** (home page of music player)
+ /browse/podcasts
+ /browse/charts
+ **/browse/genres**
+ **/browse/newreleases**
+ /browse/discover

#### /search
+ /search/recent
+ /search/results/bruno%20mars
+ **/search/artists/bruno%20mars**
+ **/search/songs/bruno%20mars**
+ **/search/albums/bruno%20mars**
+ /search/playlists/bruno%20mars
+ /search/episodes/bruno%20mars
+ /search/podcasts/bruno%20mars

#### /collection
+ **/collection/playlists**
+ /made-for-you
+ /collection/tracks
+ /collection/albums
+ /collection/artists
+ /collection/podcasts

#### /album
+ **/album/:id**

#### /artist
+ **/artist/:id**

#### /plalist
+ **playlist/:id**
(note: using the webplayer, I don't see a frontend route to create a playlist, it's most likely an ajax request)

#### /user
+ **/settings/account**
+ /account/overview/
(note: I don't know how to search for users. The only option I see is the friends tab through the app and that goes through facebook.)

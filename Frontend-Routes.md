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

### / (home page of music player)
+ **/browse/featured**

### /browse/:category
+ **/browse/featured**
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

#### /plalist
+ **playlist/:id**

#### /user
+ **/settings/account**
+ **/account/overview/**

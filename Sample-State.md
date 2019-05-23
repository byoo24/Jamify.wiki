```javascript
{
  entities: {
    users: {
      23: {
        id: 23,
        username: "jordan",
        playlist_ids: [52, 69, 72], // playlists that I am following
        following_ids: [19, 24],    // users that I am following
      },
      19: {
        id: 19,
        username: "amy",
        playlist_ids: [63, 92, 30],
        following_ids: [23, 2],
      }
    },  // users
    playlists: {
      52: {          // Official Spotify Playlists has a different header layout
        id: 52,
        name: "Today's Top Hits"
        song_ids: [209, 102, 800, 320],
        background_url: "image/file/url",
        thumbnail_url: "image/file/url",
        spotify_created: true,
      },
      69: {
        id: 69,
        name: "My Awesome Playlist",
        song_ids: [99, 222, 302, 400],
        background_url: null,
        thumbnail_url: "image/file/url",   // based on most listened to songs within playlist
        spotify_created: false,
      }
    },  // playlists
    songs: {
        101: {
            id: 101,
            title: 'Bad Idea',
            artist: 'Ariana Grande',
            length: '3:32',
            album: 'Bad Idea',
            song_url: 'aws.com/ariana_grande_bad_idea.mp3'
        },
        201: {
            id: 201,
            title: '24K',
            artist: 'Bruno Mars',
            length: '3:23',
            album: '24k Magic',
            song_url: 'aws.com/bruno_mars_24k.mp3'
        }
    },  // songs
    queue: [101, 201, 301, 401],        // An array of song_ids for continuous play. It's an array so we can Shuffle and Sort easily.
    history: [130, 230, 330, 430],      // An array of song_ids. along with Queue, Spotify has a History of songs.  Not sure how Spotify is using this. (Need to revisit this)
  }, // entities
  ui: {
    loading: true
  },
  errors: {
    login: ["Incorrect username/password"]
  },
  session: {
    currentUserId: 25
  }
}
```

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
      20: {
        id: 20,
        username: "Spotify",
        playlist_ids: [],
        following_ids: [],
      }
    },  // users

    playlists: {
      52: {          // Official Spotify Playlists has a different header layout
        id: 52,
        name: "Today's Top Hits"
        author_id: 20,
        song_ids: [209, 102, 800, 320],
        background_url: "image/file/url",
        thumbnail_url: "image/file/url",
        spotify_created: true,
      },
      69: {
        id: 69,
        name: "My Awesome Playlist",
        author_id: 23,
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
            length: '3:32',
            artist_id: 44,
            album_id: 59,
            song_url: 'aws.com/ariana_grande_bad_idea.mp3'
        },
        201: {
            id: 201,
            title: '24K',
            length: '3:23',
            artist_id: 45,
            album_id: 60,
            song_url: 'aws.com/bruno_mars_24k.mp3'
        }
    },  // songs

    albums: {
      59: {
        id: 59,
        artist_id: 99,
        title: 'Bad Idea',
      },
      60: {
        id: 60,
        artist_id: 100,
        title: '24K Magic',
      },
    }, // albums

    artists: {
      44: {
        id: 44,
        name: 'Ariana Grande',
        genre_id: 800,
      },
      45: {
        id: 45,
        name: 'Bruno Mars',
        genre_id: 800,
      }
    }, // artists

    genres: {
      800: {
        id: 800,
        category: 'pop'
      }
    }, // genres
    
  }, // entities

  current_song: 201,                   // pointer inside the queue
  queue: [101, 201, 301, 401],        // An array of song_ids for continuous play. It's an array so we can Shuffle and Sort easily.
  history: [130, 230, 330, 430],      // An array of song_ids. along with Queue, Spotify has a History of songs.  Not sure how Spotify is using this. (Need to revisit this)

  ui: {
    loading: true
  },
  errors: {
    login: ["Incorrect username/password"]
  },
  session: {
    currentUserId: 23
  }
}
```

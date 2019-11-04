```javascript
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Nikes",
        user_id: "Frank Ocean",
        album: "Blond",
        genre: "R&B"
      },
      2: {
        id: 2,
        title: "Solo",
        user_id: "Frank Ocean",
        album: "Blond"
        genre: "R&B"
      },
      3: {
        id: 3,
        title: "Self Control",
        user_id: "Frank Ocean",
        album: "Blond"
        genre: "R&B"
      }
    },
    users: {
      11: {
        id: 11,
        username: "Frank Ocean",
        email: "boysdontcry@gmail.com",        
      },
      13: {
        id: 13,
        username: "musiclover33",
        email: "musiclover33@gmail.com"
      }
    },
    Comments: {
      10: {
        id: 10,
        user_id:13,
        parent_id: 1,
        parent_type: "song"
      },
      11: {
        id: 11,
        user_id: 17,
        parent_id: 10,
        parent_type: "comment"
      },
      12: {
        id: 12,
        user_id: 13,
        parent_id: 11,
        parent_type: "comment"
      }
    },
    Likes: {
      2: {
        id: 2,
        user_id:10,
        song_id: 1,
        parent_type: "song"
      },
      11: {
        id: 11,
        user_id: 17,
        song_id: 10,
        parent_type: "comment"
      }
    },
    Playlist: {
      1: {
        id: 1,
        user_id: 13,
        title: "Simpin Music",
      }
    },
    Playlist_Songs: {
      1: {
        playlist_id: 1,
        song_id: 1,
      },
      2: {
        playlist_id: 1,
        song_id: 2,
      },
      3: {
        playlist_id: 1,
        song_id: 3,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    songForm: ["Songs must have a title, album & genre"],
    commentForm: ["Comment must have a body"],
  },
  session: { currentUserId: 25 }
}
```

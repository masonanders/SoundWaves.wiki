# State Shape

```js
{
  entities: {
    users: {
      1: {
        username: "user_1",
        iconUrl: 'some/url/path'
      },
      2: {
        username: "user_2",
        iconUrl: 'some/other/path'
      }
    },
    tracks: {
      1: {
        title: 'track_1',
        artistId: 1,
        description: 'this is the first song',
        imageUrl: 'song/image/path/1',
        audioUrl: 'audio/url/path/1'
      },
      2: {
        title: 'track_2',
        artistId: 1,
        description: 'this is the second song',
        imageUrl: 'song/image/path/2',
        audioUrl: 'audio/url/path/2'
      }
    },
    genres: {
      1: {
        genre: 'ambient'
      },
      2: {
        genre: 'hip-hop'
      }
    },
    playlists: {
      1: {
        title: 'First playlist',
        authorId: 2,
        imageUrl: 'playlist/image/url/1'
      }
    },
    playlist_tracks: {
      1: {
        playlist_id: 1,
        track_id: 5
      },
      2: {
        playlist_id: 1,
        track_id: 2
      }
    },
    likes: {
      1: {
        user_id: 1,
        entity_id: 2
      }
    },
    genre_tags: {
      1: {
        genre_id: 1,
        track_id: 2
      },
      2: {
        genre_id: 2,
        track_id: 1
      },
      3: {
        genre_id: 2,
        track_id: 2
      }
    }
    comments: {
      1: {
        content: "Awesome song!",
        audio_timestamp: 95000,
        author_id: 1,
        track_id: 2,
        parent_id: null,
        created_at: :timestamp
      }
    },
  },
  ui: {
    progressBar: {
      active: true,
      currentTrack: 1
    },
    userNavDrop: {
      active: false,
    },
    appNavDrop: {
      active: false
    }
  },
  session: {
    currentUser: {
      userId: 1,
      username: user_1,
      sessionToken: *session_token*
    }
  },
  errors: {
    entities: [],
    ui: [],
    session: [],
    other: []
  }
}
```
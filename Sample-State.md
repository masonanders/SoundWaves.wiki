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
        genre: 'ambient',
        trackIds: [2]
      },
      2: {
        genre: 'hip-hop',
        trackIds: [1, 2, 3, 4, 5]
      }
    },
    playlists: {
      title: 'First playlist',
      authorId: 2,
      trackIds: [5, 2, 7],
      imageUrl: 'playlist/image/url/1'
    },
    likes: {
      1: {
        user_id: 1,
        entity_id: 2
      }
    },
    comments: {},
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
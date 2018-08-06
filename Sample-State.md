# State Shape

```js
{
  entities: {
    users: {
      1: {
        username: "user_1",
        iconUrl: 'some/url/path',
        trackIds: [1, 2, 3, 4, 5],
        likes: [1, 3]
        commentIds: [1, 2]
      },
      2: {
        username: "user_2",
        iconUrl: 'some/other/path',
        trackIds: [6, 7, 8],
        likes: [2],
        commentIds: [3, 4]
      }
    },
    tracks: {
      1: {
        title: 'track_1',
        artistId: 1,
        description: 'this is the first song',
        imageUrl: 'song/image/path/1',
        audioUrl: 'audio/url/path/1',
        commentIds: [1, 3],
        like_ids: [3],
        genreTags: [2]
      },
      2: {
        title: 'track_2',
        artistId: 1,
        description: 'this is the second song',
        imageUrl: 'song/image/path/2',
        audioUrl: 'audio/url/path/2',
        commentIds: [2, 4],
        like_ids: [1, 2]
        genreTags: [1, 2]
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
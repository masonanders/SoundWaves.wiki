# State Shape

```
{
  entities: {
    users: {
      1: {
        username: "user_1",
        icon_url: 'some/url/path',
        track_ids: [1, 2, 3, 4, 5],
        following_ids: [2, 3, 4],
        follower_ids: [1],
        likes: [1, 3]
        comment_ids: [1, 2]
      },
      2: {
        username: "user_2",
        icon_url: 'some/other/path',
        track_ids: [6, 7, 8],
        followed_users: [1, 3, 4],
        users_following: [1],
        likes: [2],
        comment_ids: [3, 4]
      }
    },
    tracks: {
      1: {
        title: 'track_1',
        artist_id: 1,
        description: 'this is the first song',
        private: false,
        image_url: 'song/image/path/1',
        audio_url: 'audio/url/path/1',
        comment_ids: [1, 3],
        genre_tags: [2]
      },
      2: {
        title: 'track_2',
        artist_id: 1,
        description: 'this is the second song',
        private: false,
        image_url: 'song/image/path/2',
        audio_url: 'audio/url/path/2',
        comment_ids: [2, 4],
        genre_tags: [1, 2]
      }
    },
    genres: {
      1: {
        genre: 'ambient',
        track_ids: [2]
      },
      2: {
        genre: 'hip-hop',
        track_ids: [1, 2, 3, 4, 5]
      }
    },
    repots: {
      1: {
        user_id: 1,
        track_id: 6
      }
    },
    albums: {
      1: {
        title: 'First album',
        author_id: 1,
        track_ids: [1, 2, 3, 4, 5],
        image_url: 'album/image/url/1'
      }
    },
    playlists: {
      title: 'First playlist',
      author_id: 2,
      track_ids: [5, 2, 7],
      image_url: 'playlist/image/url/1'
    },
    follows: {
      1: {
        follower_id: 1,
        follower_id: 2
      }
    },
    likes: {},
    comments: {},
    messages: {}
  },
  ui: {
    progressBar: {
      active: true,
      current_track: 1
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
      user_id: null,
      username: null,
      sessionToken: null (needed?)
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
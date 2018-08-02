# State Shape

```
{
  entities: {
    users: {},
    tracks: {},
    genre_tags: {},
    repots: {},
    albums: {},
    playlists: {},
    follows: {},
    likes: {},
    comments: {},
    messages: {}
  },
  ui: {
    progressBar: {
      active: false
    },
    userNavDrop: {
      active: false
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
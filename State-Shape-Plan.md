# State Shape

```
{
  entities: {
    users: {},
    tracks: {},
    albums: {},
    playlists: {},
    follows: {},
    likes: {},
    comments: {},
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
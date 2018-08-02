# SoundCloud Schema Plan

## Users
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| username       | string    | not null, indexed, unique                 |
| password_digest| string    | not null                                  |
| session_token  | string    | not null, indexed, unique                 |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## User Emails
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| email          | string    | not null, indexed, unique                 |
| user_id        | integer   | not null, indexed                         |
| primary        | boolean   | not null                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details 
* User has many emails

## User Info
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| icon_url       | string    | not null                                  |
| bio            | text      |                                           |
| birth_year     | integer   | not null                                  |
| birth_month    | integer   | not null                                  |
| gender         | string    |                                           |
| connected apps | ???       | ???                                       |
| history        | ???       | ???                                       |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Ensure icon_url or assign default
* Ensure user is 13 or older
* Ensure gender is null or included in options
* Ask advisor about connected apps and history 

## Follows
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| follower_id    | integer   | not null, index & unique with artist_id   |
| artist_id      | integer   | not null, index & unique with follower_id |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Messages
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| author_id      | integer   | not null, indexed                         |
| recipient_id   | integer   | not null, indexed                         |
| content        | text      | not null                                  |
| read           | boolean   | not null                                  |
| parent_message | integer   |                                           |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Read default false
* Parent_message_id optional

---

## Tracks
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| title          | string    | not null, indexed                         |
| artist_id      | integer   | not null, indexed                         |
| description    | text      |                                           |
| private        | boolean   | not null                                  |
| audio_url      | string    | not null                                  |
| image_url      | string    | not null                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Character limit on title
* Description optional
* Private default `false`
* Ensure `image_url` or default 

## Comments
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| content        | text      | not null                                  |
| author_id      | integer   | not null, indexed                         |
| track_id       | integer   | not null, indexed                         |
| audio_timestamp| integer   | not null                                  |
| parent_comment | integer   |                                           |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Parent comment optional
* Index parent comment?

---

## Playlists
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| title          | string    | not null                                  |
| author_id      | integer   | not null                                  |
| image_url      | string    | not null                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Character limit on title
* Ensure image_url or default

## Playlist Tracks
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| playlist_id    | integer   | not null, indexed                         |
| track_id       | integer   | not null, indexed                         |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

---

## Albums
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| title          | string    | not null                                  |
| author_id      | integer   | not null                                  |
| image_url      | string    |                                           |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Character limit on title
* Ensure image_url or default

## Album Tracks
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| album_id       | integer   | not null, indexed                         |
| track_id       | integer   | not null, indexed                         |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  | 

---

## Likes
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| user_id        | integer   | not null, indexed & unique with entity_id |
| entity_id      | integer   | not null, indexed & unique with user_id   |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Polymorphic between tracks, playlists, and albums

## Genre
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| genre          | string    | not null, unique, indexed                 |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Genre Tags
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| tag_id         | integer   | not null, indexed & unique with entity_id |
| entity_id      | integer   | not null, indexed & unique with tag_id    |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Polymorphic between tracks and albums

## Reposts
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| user_id        | integer   | not null, indexed & unique with entity_id |
| entity_id      | integer   | not null, indexed & unique with user_id   |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Details
* Polymorphic between tracks, playlists, and albums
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

##### Associations
* has_many emails
* has_one user_info
* has_many follows
* has_many followers
* has_many authored_messages
* has_many received_messages
* has_many tracks
* has_many albums
* has_many playlists
* has_many reposts
* has_many likes
* has_many comments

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

##### Associations
* belongs_to user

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

##### Associations
* belongs_to user

## Follows
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| follower_id    | integer   | not null, index & unique with artist_id   |
| artist_id      | integer   | not null, index & unique with follower_id |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

##### Associations
* belongs_to follower
* belongs_to artist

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

##### Associations
* belongs_to author
* belongs_to recipient
* has_many responses
* belongs_to parent_message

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

##### Associations
* belongs_to artist
* has_one album, optional
* has_many playlist_collections
* has_many playlists through playlist_collections
* has_many likes
* has_many comments
* has_many reposts
* has_many genre_tags
* has_many genres through genre_tags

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

##### Associations
* belongs_to author
* belongs_to track
* has_many replies
* belongs_to parent_comment, optional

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
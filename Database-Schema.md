# SoundCloud Schema

## Users
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| username          | string    | not null, indexed, unique                 |
| email             | string    | not null, indexed, unique                 |
| password_digest   | string    | not null                                  |
| session_token     | string    | not null, indexed, unique                 |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

## User Info
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| user_id           | string    | not null                                  |
| icon_url          | string    | not null                                  |
| bio               | text      |                                           |
| birth_year        | integer   | not null                                  |
| birth_month       | integer   | not null                                  |
| gender            | string    |                                           |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

##### Details
* Ensure `icon_url` or assign default
* Ensure user is 13 or older
* Ensure `gender` is null or included in options

---

## Tracks
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| title             | string    | not null, indexed                         |
| artist_id         | integer   | not null, indexed                         |
| description       | text      |                                           |
| audio_url         | string    | not null                                  |
| image_url         | string    | not null                                  |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

##### Details
* Character limit on `title`
* Description optional
* Ensure `image_url` or default 

## Genre
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| genre             | string    | not null, unique, indexed                 |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

## Genre Tags
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| tag_id            | integer   | not null, indexed & unique with entity_id |
| track_id          | integer   | not null, indexed & unique with tag_id    |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

## Comments
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| content           | text      | not null                                  |
| author_id         | integer   | not null, indexed                         |
| track_id          | integer   | not null, indexed                         |
| audio_timestamp   | integer   | not null                                  |
| parent_comment_id | integer   | indexed                                   |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

##### Details
* `parent_comment_id` optional

---

## Playlists
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| title             | string    | not null                                  |
| author_id         | integer   | not null                                  |
| image_url         | string    | not null                                  |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

##### Details
* Character limit on `title`
* Ensure `image_url` or default

## Playlist Tracks
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| playlist_id       | integer   | not null, indexed                         |
| track_id          | integer   | not null, indexed                         |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

---

## Likes
| column name       | data type | details                                   |
| ----------------- | :-------: | :---------------------------------------- |
| id                | integer   | assigned by rails                         |
| user_id           | integer   | not null, indexed & unique with entity_id |
| entity_id         | integer   | not null, indexed & unique with user_id   |
| created_at        | datetime  | not null                                  |
| updated_at        | datetime  | not null                                  |

##### Details
* Polymorphic between tracks and playlists
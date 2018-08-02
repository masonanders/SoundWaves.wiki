# SoundCloud Schema Plan

## Users
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| username       | string    | not null, indexed, unique                 |
| password_digest| string    | not null, BCrypt assigned                 |
| session_token  | string    | not null, indexed, unique                 |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## User Email
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | assigned by rails                         |
| email          | string    | not null, indexed, unique                 |


## User Info
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| icon_url       | string    | allow nil                                 |
| bio            | text      | allow nil                                 |
| birth_year     | integer   | not null, at least 13 years old           |
| birth_month    | integer   | not null, at least 13 years old           |
| gender         | string    | includes in options                       |
| connected apps | ???       | ???                                       |
| history        | ???       | ???                                       |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Follows
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| follower_id    | integer   | not null, index & unique with artist_id   |
| artist_id      | integer   | not null, index & unique with follower_id |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Messages
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| author_id      | integer   | not null, indexed                         |
| recipient_id   | integer   | not null, indexed                         |
| content        | text      | not null                                  |
| read           | boolean   | not null, default false                   |
| parent_message | integer   | optional                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Tracks
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, assigned by rails               |
| title          | string    | not null, indexed, character limit        |
| author_id      | integer   | not null, indexed, points to user         |
| description    | text      | optional                                  |
| private        | boolean   | not null, default false                   |
| audio_url      | string    | not null                                  |
| image_url      | string    | optional                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Track Genre Tags
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, assigned by rails               |
| title          | string    | not null, indexed, maximum char set       |
| track_id       | integer   | not null, indexed                         |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Track Likes
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, assigned by rails               |
| user_id        | integer   | not null, indexed & unique with track_id  |
| track_id       | integer   | not null, indexed & unique with user_id   |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Track Reposts
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| user_id        | integer   | not null                                  |
| track_id       | integer   | not null                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Comments
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, assigned by rails               |
| content        | text      | not null, minimum of 1 char               |
| author_id      | integer   | not null, indexed, points to user         |
| track_id       | integer   | not null, indexed                         |
| audio_timestamp| integer   | not null, indexed                         |
| parent_comment | integer   | optional, indexed                         |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Playlists
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| title          | string    | not null, maximum char set                |
| author_id      | integer   | not null                                  |
| image_url      | string    | optional                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Playlist Tracks
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| playlist_id    | integer   | not null, indexed                         |
| track_id       | integer   | not null, indexed                         |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Playlist Likes
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, assigned by rails               |
| user_id        | integer   | not null, indexed & unique with playl_id  |
| playlist_id    | integer   | not null, indexed & unique with user_id   |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Playlist Reposts
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| user_id        | integer   | not null                                  |
| playlist_id    | integer   | not null                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Albums
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| title          | string    | not null, maximum char set                |
| author_id      | integer   | not null                                  |
| image_url      | string    | optional                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Album Tracks
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| album_id       | integer   | not null, indexed                         |
| track_id       | integer   | not null, indexed                         |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Album Genre Tags
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, assigned by rails               |
| title          | string    | not null, indexed, maximum char set       |
| album_id       | integer   | not null, indexed                         |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Album Likes
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, assigned by rails               |
| user_id        | integer   | not null, indexed & unique with album_id  |
| album_id       | integer   | not null, indexed & unique with user_id   |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## Album Reposts
| column name    | data type | details                                   |
| -------------- | :-------: | :---------------------------------------- |
| id             | integer   | not null, indexed, assigned by rails      |
| user_id        | integer   | not null                                  |
| album_id       | integer   | not null                                  |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |
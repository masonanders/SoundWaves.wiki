## App Root View
* `GET /` - `StaticPagesController#root`

## Backend API Endpoints

#### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

#### Users
* `GET /api/user/:id` - returns user by `:id`
* `POST /api/users` - creates new user, starts new session, and redirects to `api_user_url(:user)` or renders errors
* `PATCH /api/user/:id` - updates user info by `:user_id` with `params` and redirects to `api_user_url(:id)`
* `DELETE /api/user/:id` - destroys user by `id`, destroys session, and redirects to `static_pages_root_url`

#### Tracks
* `GET /api/tracks` - returns all relevant tracks based on `params`
* `POST /api/tracks` - creates new track and redirects to `api_track_url(:track)` or renders errors
* `GET /api/tracks/:id` - returns individual track by `:id`
* `PATCH /api/tracks/:id` - updates individual track by `:id` with `params` and redirects to `api_track_url(:id)`
* `DELETE /api/tracks/:id` - deletes individual track by `:id` and redirects to `api_tracks_url`

#### Comments
* `GET /api/tracks/:id/comments` - returns all relevant comments based on `:track_id`
* `GET /api/users/:id/comments` - returns all relevant comments based on `:author_id`
* `POST /api/tracks/:id/comments` - creates new comment on track by `:track_id` authored by `current_user` and redirects to 'api_track_url(:track)'
* `PATCH /api/tracks/:id/comments` - updates comment by `:comment_id` on track by `:track_id` only if authored by `current_user` and redirects to 'api_track_url(:track)' or renders errors
* `DELETE /api/tracks/:id/comments` - deletes comment by `:comment_id` on track by `:track_id` only if authored by `current_user` and redirects to 'api_track_url(:track)'

#### Playlists
* `GET /api/users/:id/sets` - returns all relevant playlists based on `:author_id`
* `POST /api/users/:id/sets` - creates new playlist and redirects to `api_users_playlist_url(:playlist)` or renders errors
* `PATCH /api/users/:id/sets/:id` - updates individual playlist by `:id` with `params` only if authored by `current_user` and redirects to `api_users_playlist_url(:user, :playlist)` or renders errors
* `DELETE /api/users/:id/sets/:id` - deletes individual playlist by `:id` only if authored by `current_user` and redirects to `api_users_sets_url(:user)`
* `GET /api/users/:id/sets/:id/tracks` - returns playlist by `:id` authored by `:user_id` with tracks
* `POST /api/users/:id/sets/:id/tracks` - creates track for playlist by `:id` only if authored by `:current_user` or renders errors
* `DELETE /api/users/:id/sets/:id/tracks/:id` - destroys individual track from playlist by `:id` only if authored by `:current_user` and redirects to `api_users_set_url(:user, :playlist)`

#### Likes
* `GET /api/tracks/:id/likes` - returns all relevant likes based on `:track_id`
* `POST /api/tracks/:id/likes` - creates a like for track by `:track_id` by `current_user`
* `DELETE /api/tracks/:id/likes/:id` - destroys a like by `:id` for track by `:track_id` only if owned by `current_user`
* `GET /api/playlists/:id/likes` - returns all relevant likes based on `:playlist_id`
* `POST /api/tracks/:id/likes` - creates a like for playlist by `:playlist_id` by `current_user`
* `DELETE /api/tracks/:id/likes/:id` - destroys a like by `:id` for playlist by `:playlist_id` only if owned by `current_user`
* `GET /api/users/:id/likes` - returns all relevant likes based on `:user_id`
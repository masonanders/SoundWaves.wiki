## Frontend Routes
* /stream (home/news feed)
* /{username} (user page)
  * /{username}/tracks (user tracks)
  * /{username}/sets (user playlists)
  * /{username}/comments (user comments index)
  * /{username}/likes (user likes index)
* /{artist}/{title} (song show page)
* /upload (upload song)
* /tags/{genre} (song index of genre)

## Backend Routes
* /home (root)
* /api/
  * /api/session (login/logout)
  * /api/tracks (tracks index)
    * /api/tracks/{id} (individual track)
    * /api/tracks/{id}/comments (track comments)
    * /api/tracks/{id}/likes (track likes)
  * /api/users (users index)
    * /api/users/{id}
      * /api/users/{id}/tracks (user's tracks index)
      * /api/users/{id}/comments (user's comments index)
      * /api/users/{id}/sets (user's playlist index)
        * /api/users/{id}/sets/{id} (playlist show)
      * /api/users/{id}/likes (user's likes index)

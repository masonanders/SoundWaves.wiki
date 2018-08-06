## Components
#### StreamContainer
* StreamShow
  * TrackIndex
    * TrackIndexItem
#### TracksIndexContainer
* TracksIndex
  * TracksIndexItem
#### TrackShowContainer
* TrackShow
  * TrackShowItem
  * CommentsIndex
    * CommentIndexItem
  * GenreIndex
    * GenreIndexItem
#### UserShowContainer
* UserShow
  * UserTracks
    * UserTracksIndex
      * UserTrackIndexItem
  * UserSets
    * UserSetsIndex
      * UserSetsIndexItem
#### UploadContainer
* TrackForm
  * GenreTagIndex
    * GenreTagIndexItem
#### NewSession
* NewSessionContainer
  * LogInForm
  * SignUpForm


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
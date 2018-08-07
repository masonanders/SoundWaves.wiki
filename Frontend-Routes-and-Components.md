## Components

#### StreamContainer
* `/stream`
  * `StreamShow`
    * `TrackIndex`
      * `TrackIndexItem`

#### PlaylistTracksContainer
* `/:author/sets/:playlist`
  * `PlaylistShow`
    * `TracksIndex`
      * `TracksIndexItem`

#### TrackShowContainer
* `/:author/:track`
  * `TrackShow`
    * `TrackShowItem`
  * `CommentsIndex`
    * `CommentIndexItem`
  * `GenreIndex`
    * `GenreIndexItem`

#### UserShowContainer
* `/:username`
  * `UserShow`
* `/:username/tracks`
  * `UserTracks`
    * `UserTracksIndex`
      * `UserTrackIndexItem`
* `/:username/sets`
  * `UserSets`
    * `UserSetsIndex`
      * `UserSetsIndexItem`
* `/:username/comments`
  * `UserComments`
    * `UserCommentsIndex`
      * `UserCommentsIndexItem`
* `/:username/likes`
  * `UserLikes`
    * `UserLikesIndex`
      * `UserLikesIndexItems`

#### UploadContainer
* `/upload`
  * `TrackForm`
    * `GenreTagIndex`
      * `GenreTagIndexItem`

#### NewSession
* `NewSessionContainer`
  * `/login`
    * `LogInForm`
  * `/signup`
    * `SignUpForm`

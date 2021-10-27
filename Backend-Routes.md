## HTML
  * `GET/StaticPagesController#root` 
## API Endpoints
### `users`

  * `GET /api/users` - returns the user information of channels, videos uploaded, channel subscriptions
  * `POST /api/users` - sign up
 
### `session`

  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `videos`
  * `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
  * `GET /api/videos/:video_id` - returns video, associated comments, likes, dislikes
  * `POST /api/videos/:video_id/comments/new` - creates a new comment on current video
  * `PATCH /api/videos/:video_id/comments/:commentId` - edits a comment on current video`
  * `DELETE /api/videos/:video_id/comments/:commentId` - deletes a comment on current video

### `channels`
  * `GET /api/channel/:channel_id` - returns channel, associated videos, and channel information
  * `POST /api/channels` - creates new channel
  * `PATCH /api/channels/:channel_id` - edits channel 
  * `DELETE /api/channels/:channel_id` - deletes channel 

### `likes`
  * `POST /api/likes` - like a video
  * `DELETE /api/likes/:likeId` - unlike a video

### `dislikes`
  * `POST /api/dislikes` - dislike a video
  * `DELETE /api/dislikes/:dislikeId` - remove dislike from video
# `API Endpoints`
## `Users`
  * `POST /api/users` - Sign up

## `Session`
  * `GET /api/session` - Restore session
  * `POST /api/session` - Log in
  * `DELETE /api/session` - Log out

## `Tracks`
  * `GET /api/tracks/:trackId` - Reads a single track
  * `POST /api/tracks` - Upload a new track
  * `PATCH /api/tracks/:trackId` - Edit a specific track
  * `DELETE /api/tracks/:trackId` - Delete a specific track

## `Comments`
  * `POST /api/comments` - Create a comment
  * `PATCH /api/comments/:commentId` - Edit a specific
  * `DELETE /api/comments/:commentId` - Delete a specific comment

## `Likes`
  * `POST /api/tracks/:trackId/likes` - Add a reaction
  * `DELETE /api/tracks/:trackId/likes` - Delete a reaction
# API Routes

## Songs: 
GET `/api/songs`
> get all songs
	
GET `/api/songs/:songId`
> get song by ID
	
POST `/api/songs`
> upload a new song

PUT `/api/songs/:songId`
> update song information by ID

DELETE `/api/songs/:songId`
> delete a song by ID

## Users:
GET `/api/users`
> get all users

POST `/api/users`
> create a user

PUT `/api/users/:userId`
> update a user by ID

## Comments:
GET `/api/comments/:commentId`
> get one comment by ID

GET `/api/songs/:songId/comments`
> get all comments for specified song

POST `/api/comments`
> create a comment

PUT `/api/comments/:commentId`
> update a comment by ID

DELETE `/api/comments/:commentId`
> delete a comment by ID

## Genres:
GET `/api/genres`
> get all genres

## Playlists:
GET `/api/playlists`
> get all playlists
	
GET `/api/playlists/:playlistId`
> get playlist by ID

POST `/api/playlists`
> create a new playlist

PUT `/api/playlists/:playlistId`
> update playlist by ID

DELETE `/api/playlists/:playlistId`
> delete a song by ID

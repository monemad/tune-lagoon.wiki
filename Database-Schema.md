![db schema](https://i.imgur.com/SPP7jzM.png)

Ref: songs.userId > users.id  
Ref: song_genre_join.songId > songs.id  
Ref: song_genre_join.genreId > genres.id  
Ref: comments.userId > users.id  
Ref: comments.songId > songs.id  
Ref: song_likes.userId > users.id  
Ref: song_likes.songId > songs.id  
Ref: playlists.userId > users.id  
Ref: song_playlist_join.songId > songs.id  
Ref: song_playlist_join.playlistId > playlists.id  
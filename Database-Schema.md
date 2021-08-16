![db schema](https://i.imgur.com/sVV9OXt.png)

---
## Users 

| id | firstName | lastName | username | email | hashedPassword | avatarUrl |
| - | - | - | - | - | - | - |
| serial | string | string | string | string | string | binary string | string |

---
## Songs

| id | title | songUrl | artworkUrl | userId |
| - | - | - | - | - |
| serial | string | string | string | integer |

> Foreign Key `Songs.userId` references `Users.id`  

---
## Song_Likes

| id | songId | userId |
| - | - | - |
| serial | int | int |

> Foreign Key `Song_Likes.songId` references `Songs.id`  
> Foreign Key `Song_Likes.userId` references `Users.id`  

---
## Comments

| id | content | timeElapsed | songId | userId |
| - | - | - | - | - |
| serial | string | int | int | int |

> Foreign Key `Comments.songId` references `Songs.id`
> Foreign Key `Comments.userId` references `Users.id`      

---
## Playlists

| id | name | private | userId |
| - | - | - | - |
| serial | string | boolean | int |

> Foreign Key `Playlists.userId` references `Users.id`  

---
## Song_Playlist_Joins
| id | songId | playlistId |
| - | - | - |
| serial | int | int |

> Foreign Key `Song_Playlist_Joins.songId` references `Songs.id`  
> Foreign Key `Song_Playlist_Joins.playlistId` references `Playlists.id`  

---
## Genres
| id | genre |
| - | - |
| serial | string |

---
## Song_Genre_Joins
| id | songId | genreId |

> Foreign Key `Song_Genre_Joins.songId` references `Songs.id`  
> Foreign Key `Song_Genre_Joins.genreId` references `Genres.id`  
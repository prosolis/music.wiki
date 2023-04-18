There are currently three different tables in the ProsolisBot database:

* song_info
  * Stores basic information about each song's artist, artist social media/store links
* song_likes
  * Stores records of each like received on a per-song and per-user basis
* song_plays
  * Stores per-song play history

## song_info table schema:

| field name        | field type                              |
|-------------------|-----------------------------------------|
| id                | UNSIGNED INT PRIMARY KEY AUTO_INCREMENT |
| fingerprint       | LONGBLOB NOT NULL                       |
| artist            | VARCHAR(255) NOT NULL                   |
| title             | VARCHAR(255) NOT NULL                   |
| artist_youtube    | VARCHAR(255)                            |
| artist_bandcamp   | VARCHAR(255)                            |
| artist_spotify    | VARCHAR(255)                            |
| artist_applemusic | VARCHAR(255)                            |
|                   |                                         |


## song_likes table schema:

| field name  | field type                              |
|-------------|-----------------------------------------|
| id          | UNSIGNED INT PRIMARY KEY AUTO_INCREMENT |
| fingerprint | LONGBLOB NOT NULL                       |
| user_id     | VARCHAR(255) NOT NULL                   |
| timestamp   | DATETIME                                |

## song_plays table schema:

| field name  | field type                              |
|-------------|-----------------------------------------|
| id          | UNSIGNED INT PRIMARY KEY AUTO_INCREMENT |
| fingerprint | LONGBLOB NOT NULL                       |
| timestamp   | DATETIME                                |
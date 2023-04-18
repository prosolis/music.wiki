There are currently three different tables in the CamerBot database:

* songinfo
  * Stores basic information about each song's artist, artist social media/store links
* songlikes
  * Stores records of each like received on a per-song and per-user basis
* songplays
  * Stores per-song play history

## songinfo table schema:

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


## songlikes table schema:

| field name  | field type                              |
|-------------|-----------------------------------------|
| id          | UNSIGNED INT PRIMARY KEY AUTO_INCREMENT |
| fingerprint | LONGBLOB NOT NULL                       |
| user_id     | VARCHAR(255) NOT NULL                   |
| timestamp   | DATETIME                                |

## songplays table schema:

| field name  | field type                              |
|-------------|-----------------------------------------|
| id          | UNSIGNED INT PRIMARY KEY AUTO_INCREMENT |
| fingerprint | LONGBLOB NOT NULL                       |
| timestamp   | DATETIME                                |
There are currently four different tables in the CamerBot database:

* artist_info
  * Stores artist info including social media/store links
* song_info
  * Stores basic information about each song, including a precomputed song like total.
* song_likes
  * Stores records of each like received on a per-song and per-user basis
* play_history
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
| songlikes         | UNSIGNED INT                            |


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

Postgresql creation script:
````
CREATE TABLE artist_info (
  id SERIAL PRIMARY KEY,
  artist_name VARCHAR(255) NOT NULL,
  youtube VARCHAR(255),
  bandcamp VARCHAR(255),
  spotify VARCHAR(255),
  applemusic VARCHAR(255)
);

CREATE TABLE song_info (
  id SERIAL PRIMARY KEY,
  fingerprint VARCHAR(8192) NOT NULL,
  artist_id INT NOT NULL,
  CONSTRAINT fk_artistid FOREIGN KEY (artist_id) REFERENCES artist_info (id),
  title VARCHAR(255) NOT NULL,
  song_likes_count INT DEFAULT 0
);

CREATE TABLE play_history (
  id BIGSERIAL PRIMARY KEY,
  song_id INT NOT NULL,
  CONSTRAINT fk_songid FOREIGN KEY (song_id) REFERENCES song_info (id),
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TYPE platform AS ENUM('Youtube', 'Twitch', 'Kick', 'OnlyFans', 'Instagram');

CREATE TABLE song_likes (
  id SERIAL PRIMARY KEY,
  song_id INT NOT NULL,
  CONSTRAINT fk_songid_songlikes FOREIGN KEY (song_id) REFERENCES song_info (id),
  user_id VARCHAR(255) NOT NULL,
  platform_name platform DEFAULT 'Youtube',
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
````
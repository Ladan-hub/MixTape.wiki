## Users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | text      | not null              |
| email       | text      | not null, unique      |
| password    | text      | not null              |
| isArtist    | boolean   | not null              |





## Playlists
| column name | data type | details               |
|-------------|-----------|-----------------------|
| TapeSongs   | integer   | not null, primary key |
| songId      | integer   | not null, foreign key |
| tapeId      | Integer   | not null, foreign key |

* `songId` references `Songs` table
* `tapeId` references `Tapes` table

## Tapes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| tapeName    | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |

* `userId` references `Users` table

## RatingSongs

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| ratingId    | integer   | not null, foreign key |
| songId      | Integer   | not null, foreign key |

* `ratingId` references `Ratings` table
* `songId` references `Songs` table

## Ratings

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| ratings      | integer   | not null              |
| songId       | integer   | not null, foreign key |
| content      | text      | not null              |
| userId       | integer   | not null, foreign key |
| date_created | date      | not null              |
| date_edited  | date      | not null              |

* `songId` references `Songs` table
* `userId` references `Users` table

## Songs

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| listenCount | integer   | not null              |
| releaseDate | datetime  | not null              |
| artistName  | string    | not null              |
| album       | string    |                       |
| lyrics      | string    |                       |
| songImg     | string    |                       |
| youtubeURL  | string    | not null              |
| amazonURL   | string    | not null              |
| spotifyURL  | string    | not null              |




[MixTape DB Schema](https://drawsql.app/a-a2-22-mixtape-/diagrams/mixtape-feature-list)

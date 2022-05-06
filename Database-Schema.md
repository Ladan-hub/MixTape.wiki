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
| TapeSongs   | integer   | Not Null, primary key |
| songId      | integer   | Not Null, foreign key |
| tapeId      | Integer   | Not Null, foreign key |

* `songId` references `Songs` table
* `tapeId` references `Tapes` table

## Tapes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| tapeName    | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |

* 'userId' references 'users' table

## RatingSongs

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | Not Null, primary key |
| ratingId    | integer   | Not Null, foreign key |
| songId      | Integer   | Not Null, foreign key |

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

[MixTape DB Schema](https://drawsql.app/a-a2-22-mixtape-/diagrams/mixtape-feature-list)


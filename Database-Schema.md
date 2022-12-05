## Users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | text      | not null              |
| email       | text      | not null, unique      |
| password    | text      | not null              |



## Playlists
| column name | data type | details               |
|-------------|-----------|-----------------------|
| Id          | integer   | not null, primary key |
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
| content      | text      | not null              |
| userId       | integer   | not null, foreign key |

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
| albumName   | string    |                       |
| songImg     | string    |                       |
| youtubeURL  | string    | not null              |



<img width="1017" alt="Screen Shot 2022-12-05 at 12 20 49 PM" src="https://user-images.githubusercontent.com/77522504/205735323-5eabc928-60e6-4795-82f0-04ba5abefce4.png">




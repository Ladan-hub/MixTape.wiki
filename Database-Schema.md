## Users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | text      | not null, primary key |
| email       | text      | not null, primary key |
| password    | text      | not null, primary key |
| isArtist    | boolean   | not null, primary key |

* foreignkey

# Tapes








## RatingSongs

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | Not Null, primary key |
| ratingId    | integer   | Not Null, foreign key |
| songId      | Integer   | Not Null, foreign key |

* foreignkey

[MixTape DB Schema](https://drawsql.app/a-a2-22-mixtape-/diagrams/mixtape-feature-list)


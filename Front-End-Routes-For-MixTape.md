## Log in page
Displays a Log-in form, and logout.

> `GET /`

> `POST /`

> `POST /logout`

## Sign up page 
Displays a sign up form
> `GET /register`

> `POST /register`

## Home page
Displays MixTape home page
> `GET /home`

## Song page
Displays Song's detail page, and add a song to user's playlists
> `GET /songs/:id`

> `POST /songs/:id`

## Tapes page
Create a new tape, read a list of user's tapes, view all songs in a single tape, and update a tape name
> `POST /users/:id/tapes`

> `GET /users/:id/tapes`

> `GET /users/:userId/tapes/:tapeId`

> `POST /users/:userId/tapes/:tapeId`


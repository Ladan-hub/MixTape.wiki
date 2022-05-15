## Log in page
Displays a Log-in form

> `GET /`

> `POST /`

## Sign up page 
Displays a sign up form
> `GET /signup`

> `POST /signup`

## Home page
Displays MixTape home page
> `GET /home`

## Song page
Displays Song's detail page
> `GET /songs/:id`
Add a song to user's playlists
> `POST /songs/:id`

## Tapes page
Create a new tape
> `POST /users/:id/tapes`
Read a list of user's tapes
> `GET /users/:id/tapes`
View all songs in a single tape
> `GET /users/:userId/tapes/:tapeId`
Update a tape name
> `POST /users/:userId/tapes/:tapeId`


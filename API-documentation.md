MixTape web uses the following API routes to dynamically update the page to create an interactive feel for the user for specific features.

## Reviews
A logged-in user may delete and edit one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.

> `DELETE /api/songs/:id/reviews:id`

> `PUT /api/songs/:id/reviews:id`


## Songs from a playlist
A logged-in user may delete one of their own songs in a playlist, removing it from the list of visible reviews without causing a refresh/redirect.

> `DELETE /api/playlists/:id`




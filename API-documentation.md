MixTape web uses the following API routes to dynamically update the page to create an interactive feel for the user for specific features.

## Reviews
A logged-in user may delete and edit one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.

> `DELETE /api/songs/:id/reviews:id`

> `PUT/PATCH /api/songs/:id/reviews:id`

Question: Instead of redirecting to the new "review" page, we will just post our reviews under the Song detail page. And add "delete" and "edit" buttons. How can we do API and front-end route?

## Songs from a playlist
A logged-in user may add or delete one of their own songs in a playlist, removing it from the list of visible reviews without causing a refresh/redirect.

> `POST /playlists /:id`

> `Delete /playlists /:id`

Question: Our complete route would be /users/:id/playlist/:id. If I want to delete a song from our playlist, how can we do that?

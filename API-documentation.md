# API-Routes
MixTape web uses the following API routes to dynamically update the page to create an interactive feel for the user for specific features.

## Reviews
A logged-in user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.

`DELETE /api/reviews:id`

## Listened to and Interested In
A logged-in user can click the "Listened to" and "Interested In" buttons without causing a refresh/redirect.

`POST /api/songs/:id/listened`

`POST /api/songs/:id/interested`

`DELETE /api/songs/:id/listened`

`DELETE /api/songs/:id/interested`

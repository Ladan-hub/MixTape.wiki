## Signing Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /register page:
> * I would like to be able to enter my email, username, and password on a clearly laid out form.
> * I would like the website to log me in upon successful completion of the sign-up form.
* When I enter invalid data on the sign-up form:
> * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> * So that I can try again without needing to refill the forms I entered valid data into.

## Logging in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the / page:
> *  I would like to be able to enter my email and password on a clearly laid out form.
> * I would like the website to log me in upon successful completion of the form.
* When I enter invalid data on the log-up form:
> * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> * So that I can try again without needing to refill the forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like to be able to explore the site as a guest without signing up or logging in.
* When I’m browsing the site as an unregistered user, I'm on the /home page:
> * I can access certain functionalities, such as viewing song detail pages and listening to song samples, but cannot do things available to registered users, for example adding to playlists.
> * Attempting to access these features will prompt me to log in/sign up.
* When I'm on the login pages:
> * I can click on a Demo User button to log me in and allow me access as a normal user.
> * I can browse song home page, but cannot add songs to my own playlists/tapes.

## Log Out
As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
> * I can log out of my account and be redirected to the version of the same page without registered user functionalities.

## Homepage
As a user, I want to be able to browse the library and view songs as well as add/delete from my playlists.
* When I'm not logged in and I’m on the  ‘/’  page:
> * I will be presented a collection of popular, recent released songs.

## Song Page
As a logged-in or logged-out or unregistered user, I want to be able to browse the library and view the details page of any song stored on the site.
* When I'm on the /songs/:id page:
> * I can view the song’s details, such as artists, player buttons, info, image, and outsourcing links.
> * While able to view all these things, I won’t be able to edit or add any info to these fields unless I was logged in. I would only be able to add a song to the playlist when I'm logged in. 

## Tapes Page
As a logged-in user, I want to be able to create a new tape, view a list of tapes I created, view all songs in a tape, and edit my tapes by clicking an Edit or Delete button associated with the tape in the /users/:userId/tapes/:tapeId page.



## Signing Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
> * I would like to be able to enter my email, username, and password on a clearly laid out form, or be given the choice to login through a third party such as Spotify, Youtube, or Apple Music.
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
> * I can access certain functionalities, such as viewing song pages and listening to song samples, but cannot do things available to registered users, such as rating, adding to tapes, or writing reviews.
> * Attempting to access these features will prompt me to log in/sign up.
* When I'm on either the /signup or /login pages:
> * I can click on a Demo User button to log me in and allow me access as a normal user.
> * I can browse playlists and tapes, but cannot add songs to my own playlists/tapes, write reviews, or upload music.

## Log Out
As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
> * I can log out of my account and be redirected to the version of the same page without registered user functionalities.

## Homepage
As a user, I want to be able to browse the library and view songs as well as add/delete from my playlists.
* When I'm not logged in and I’m on the  ‘/’  page:
> * I will be presented a collection of popular, recommended, and “go back to listening” playlists and songs.
* When I'm on the /user/:id page: 
> * I can see that user’s playlists and be able to access one by clicking a play button.
> * I’m able to browse and search any songs through a search bar, which will direct me to a specific song’s page. 
> * On that page, I will be able to access the page view of that song, as detailed below.

## Song Page
As a logged-in or logged-out or unregistered user, I want to be able to browse the library and view the details page of any song stored on the site.
* When I'm on the /songs/:id page:
> * I can view the song’s associated reviews, ratings, player buttons, info, image, listens, and outsourcing links.
> * While able to view all these things, I won’t be able to edit or add any info to these fields unless I was logged in. I would only be able to add a song if I were an Artist myself, or edit pre-existing info if I had Admin privileges. 

## Updating Reviews
As a logged-in user, I want to be able to edit my song reviews by clicking an Edit button associated with the review on the /songs/:id/reviews/:reviewsId page.
> * I can click "Edit" to make permanent changes to reviews I have posted.
> * I can click “Delete” to get rid of the review entirely.

## Updating Tapes
As a logged-in user, I want to be able to edit my tapes by clicking an Edit or Delete button associated with the tape in the /users/userTapes/:id page.
> * I can click "Edit" to add or delete songs from the playlist and “Save” to save my changes.
> * I can click “Delete” to remove the Tape from my library.

## Ratings
As a logged in user, there is an input box allowing me to rate the song.
* When I’m on the ‘/song/:id/ratings’ page, I can view the average score for that song.


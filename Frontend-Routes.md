# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`


### Log out page

This page displays a redirect to the homepage 

* `POST /logout`
* `GET /`

### Home page

## `/`

This page displays the most recent Pins and their name and short description, as well as a navigation bar with login/signup or logout buttons. 
* `GET /`


### Pins Page

## `/pins/:id`

This page displays the Pins details with its features, name, description, and comments, as well as a navigation bar with login/signup or logout buttons.  Each Pin has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can add pins to a board and also leave a comment on this page.

* `GET /pins/:id`
* `POST /pins/:id/boards/:id`
* `POST /pins/:id/comments`
* `POST /pins/new`
* `PUT /pins/:id`
* `DELETE /pins/:id/comment`
* `DELETE /pins/:id`

### Boards

## `/boards`

## This page displays the boards that a user adds pins to as well as the navigation bar with a login/signup or logout button. Each pin has the capability to be added to the board, as well as being able to be deleted and update.

* `GET /boards`
* `GET /boards/:id`
* `POST /boards`
* `PUT /boards/:id`
* `DELETE /bards/:id`

### Comments

## `/pins`

## This page displays the pins with the corresponding comments as well as a navigation bar with with a login/signup or logout button. Each logged in user can get all comments, post a review and delete a review that they created. 

* `GET /pins/:id/comments`
* `POST /pins/:id/comments`
* `PUT /pins/:id/comments/:id`
* `DELETE /comments/:id`

### Images

## `/pins/:id`

## This page displays an image of the pin as well as a navigation bar with a login/signup or logout button. Each logged in user can load, post and delete an image to a pin listing. 

* `GET /pins/:id/`
* `POST /pins/new`
* `DELETE /pins/images/:id`

### Search 

## `/pins/search`

## This feature allows you to search a keyword which will pull up all pins that is associated with that word

* `POST /search`
# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users 
* Users can sign up for a new account as well as login and log out 

 * `POST /api/login`
 * `POST /api/signup`
 * `POST /api/logout`

## Landing Page
* Users can load all pins on the landing page where they can view lots of various images

  * `GET /api/landing`

## Pins

* A logged in user can load, add, delete, and update pins listed in their boards.
  * `GET /api/pins`
  * `GET /api/pins/:id`
  * `POST /api/pins`
  * `PUT /api/pins/:id`
  * `DELETE /api/pins/:id`
  
 [ * `GET /api/users/:id/boards/:name/pins`
  * `GET /api/users/:id/boards/:name/pins/:id`
  * `POST /api/users/:id/boards/:id/pins`
  * `PUT /api/users/:id/boards/:id/pins/:id`
  * `DELETE /api/users/:id/boards/pins/:id`]

## Boards
* A logged in user can load, add, delete, and update a list of boards on their Pinterest account. 
  * `GET /api/users/:id/boards`
  * `GET /api/users/:id/boards/:id`
  * `POST /api/users/:id/boards`
  * `PUT /api/users/:id/boards/:id`
  * `DELETE /api/users/:id/boards/:id`

## Comments

* A logged in user can leave a comment for a product as well as load, delete and update.
   * `GET /api/pins/:id/comments`
   * `POST /api/pins/:id/comments`
   * `PUT /api/pins/:id/comments/:id`
   * `DELETE /api/pins/comments/:id`


## Images 

* A logged in user can load, add and delete an image for a pin

  * `GET /api/pins/:id/images`
  * `POST /api/pins/:id/images`
  * `DELETE /api/images/:id`

## Search

* A user can do a search for pins using keywords correlating to the name of the pin

  * `POST /api/pins/search`
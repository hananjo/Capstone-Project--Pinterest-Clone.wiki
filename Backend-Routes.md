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
  * `GET /api/pin`
  * `GET /api/pin/:id`
  * `POST /api/pin`
  * `PUT /api/pin/:id`
  * `DELETE /api/pin/:id`
  
 [ * `GET /api/users/:id/boards/:name/pins`
  * `GET /api/users/:id/boards/:name/pins/:id`
  * `POST /api/users/:id/boards/:id/pins`
  * `PUT /api/users/:id/boards/:id/pins/:id`
  * `DELETE /api/users/:id/boards/pins/:id`]

## Boards
* A logged in user can load, add, delete, and update a list of boards on their Pinterest account. 
  * `GET /api/users/:id/boards`
  * `GET /api/users/:id/boards/:name`
  * `POST /api/users/:id/boards`
  * `PUT /api/users/:id/boards/:name`
  * `DELETE /api/users/:id/boards/:name`

## Comments

* A logged in user can leave a comment for a product as well as load, delete and update.
   * `GET /api/pin/:id/comments`
   * `POST /api/pin/:id/comments`
   * `PUT /api/pin/:id/comments/:id`
   * `DELETE /api/pin/comments/:id`


  [* `GET /api/users/:id/boards/:id/pins/:id/comments`
  * `POST /api/users/:id/boards/:id/pins/:id/comments`
  * `PUT /api/users/:id/boards/:id/pins/:id/comments/:id`
  * `DELETE /api/users/:id/boards/:id/pins/:id/comments/:id`]

## Images 

* A logged in user can load, add and delete an image for a pin

  * `GET /api/pins/:id/image`
  * `POST /api/pins/:id/image`
  * `DELETE /api/image/:id`

## Search

* A user can do a search for pins using keywords correlating to the name of the pin

  * `POST /api/users/:id/search`
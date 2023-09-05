# Database Schema and Backend Routes

## Database Schema

<img width="851" alt="Schema" src="https://github.com/hcoates86/etsy-clone/assets/115696699/a168f279-1435-4a31-9023-1c541630bb3b">


## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Product Listings
`GET /api/listings/`
* Returns the information for all product listings

`POST /api/new-listing/`
* Creates a product listing

`GET /api/listing/:id`
* Returns the information for one product listing

`DELETE /api/listing/:id`
* Deletes a product listing

### Reviews
`GET /api/reviews/`
* Returns the information for all reviews written by the current user

`GET /api/listing/:id/reviews/`
* Returns all reviews belonging to a listing

`POST /api/listing/:id/`
* Creates a new review for a product listing

`GET /api/listing/review/:id`
* Returns the information for one review

`PUT /api/review/:id`
* Edits a review

`DELETE /api/review/:id`
* Deletes a review

### Images
`POST /api/images/`
* Creates a new image

`DELETE /api/images/:id`
* Deletes an image
# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## 1. Product Listings

### Create Product Listings

* As a logged in user, I want to be able to post new Product Listings.
  * When I'm on the `/new-listing` page:
    * I can write and submit a new Product Listing.
      * So that I can share my products for sale.

### Viewing Product Listings

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Product Listings.
  * When I'm on the `/listings` page:
    * I can view the ten most recently posted Product Listings.
      * So that I can read and buy products.

* As a logged in _or_ logged out user, I want to be able to view a specific Product Listings and its associated Reviews.
  * When I'm on the `/listing/:id` page:
    * I can view the content of the Product Listing, as well as the associated Reviews.
      * So that I can read a listing and leave a review.

### Updating Product Listings

* As a logged in user, I want to be able to edit my Product Listings by clicking an Edit button associated with the Product Listings anywhere that Product Listings appears.
  * When I'm on the `/listings`, `/listing/:id`, or `/users/:id/listings` pages:
    * I can click "Edit" to make permanent changes to Product Listings I have posted.
      * So that I can fix any errors I make in my Product Listings.

### Deleting Product Listings

* As a logged in user, I want to be able to delete my Product Listings by clicking a Delete button associated with the Product Listing anywhere that Product Listing appears.
  * When I'm on the `/listings`, `/listing/:id`, or `/users/:id/listings` pages:
    * I can click "Delete" to permanently delete a Product Listings I have posted.
      * So that when I realize I shouldn't have posted something for sale, I can easily remove it.

## 2. Reviews

### Create Reviews

* As a logged in user, I want to be able to post new reviews.
  * When I'm on the `/reviews` page:
    * I should be able to click on the "create review" button.
    * I can write and submit a new review on a Product Listing.
    * So that I can share my comments with the world about that Product Listing.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent reviews on a Product Listing.
  * When I'm on the `/listings` page:
    * I can view the ten most recently posted reviews.
      * So that I can read and judge the product being reviewed.

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the Review.
  * When I'm on the `/listing/:id` page:
    * I can click "Edit" to make permanent changes to reviews that I have posted.
      * So that I can fix any errors I make in my reviews.

### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the Review.
  * When I'm on the `/listing/:id` page:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.



## 3. Shopping Cart
### Add Product to Cart

* As a logged in or logged out user, I want to be able to add an item to my cart.
  * When I'm on the `/listing/:id` page:
    * I should be able to click on the "add to cart" button.
    * So that I can buy it.

### Viewing Shopping Cart

* As a logged in _or_ logged out user, I want to be able to view everything in my Shopping Cart.
  * When I'm on the `/cart` page:
    * I can view every item in my Shopping Cart.
      * So that I can decide if I want it or not.

### Updating Shopping Cart

* As a logged in or logged out user, I want to be able to edit my Shopping Cart by clicking a quantity button associated with the cart item.
  * When I'm on the `/cart` page:
    * I can click "Edit" to make change the quantity of the item I'm purchasing.
      * So that I can buy the right amount I need.

### Deleting Shopping Cart Items

* As a logged in or logged out user, I want to be able to delete my reviews by clicking a Remove button associated with the cart item.
  * When I'm on the `/cart` page:
    * I can click "Remove" to permanently remove an item from my cart.
      * So that when I realize I shouldn't buy something, I can easily remove it.


## 4. Search
* Logged in or logged out users can search for listings

# Bonus Features
## 5. Categories
* Categories to organize listings

## 6. Favorites
* Add listings to user favorites

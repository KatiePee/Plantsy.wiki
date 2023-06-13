### Database Schema


<img width="1013" alt="Screenshot 2023-06-13 at 11 47 02 AM" src="https://github.com/KatiePee/Plantsy/assets/116468549/43618669-ad86-477c-b24b-dde6f37703c5">

### Backend Routes

## Users
`GET /api/users/`
* Returns the information for all users

`/api/users/:id`
* Returns the information for one user

## Session
`GET /api/auth/`
* Return the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

## Listings
`GET /api/listings`
* Returns all listings

`POST /api/listings`
* Creates a listing

`PUT /api/listings/:id`
* Updates a listing

`DELETE /api/listings/:id`
* Deletes a listing

## Reviews
`GET /api/listings/:id/reviews`
* Get all reviews for a listing

`POST /api/listings/:listingId/reviews`
* Create a review for a listing

`PUT /api/reviews/:reviewId/`
* update a review for a listing

`DELETE /api/reviews/:reviewId`
* Delete a review for a listing

## Wishlist
`POST /api/listing/:listingId/wishlist`
* Create a like for an item

`DELETE /api/listing/:listingId/wishlist`
* Deletes a like for an item

## Orders
'POST /api/users/:userId/order


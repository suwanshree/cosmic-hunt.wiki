# API-Routes

This web app uses the following API routes to dynamically update the page within certain features in a manner that simulates a single-page app experience for the user.

## Products
* A logged in user can delete their own products without causing a redirect or refresh of the list of visible products
  * `DELETE /api/products/:id`
* A logged in user can update their own products without causing a redirect or refresh of the list of visible products
  * `POST /api/questions/:id`

## Reviews
* A logged in user can delete their own reviews without causing a redirect or refresh of the list of visible reviews
  * `DELETE /api/reviews/:id`
* A logged in user can update their own reviews without causing a redirect or refresh of the list of visible reviews
  * `POST /api/reviews/:id`


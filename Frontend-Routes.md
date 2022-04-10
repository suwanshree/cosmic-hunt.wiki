## /
This page displays the splash page with a brief description of the site along with the navigation bar for Login, logout, Demo, Sign-up, Home and Products buttons for the respective functions. The navigation bar is inherited on all pages and displayed as a fixed item on the top. Logged-in users will have an option to host/add a new product as well. All form fields are modals and are displayed on top of any open page.
* `GET /`

***

## /products
This page displays all the products available in the site. Displaying a small card with the product title and image. Clicking on a particular product will redirect to the selected products single product page.
* `GET /products`
* `POST /products`

***

## /products/:id
This page will display the single product page associated with the id of the selected product along with any associated reviews. Logged in users can edit/delete their own products. Logged in users can add new reviews onto the discussion or edit/delete their previous reviews as well.
* `GET /products/:id`
* `POST /products/:id`
* `DELETE /products/:id`
* `GET /reviews/:id`
* `POST /reviews/:id`
* `DELETE /reviews/:id`
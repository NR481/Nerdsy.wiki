# User-facing Routes

## /
### This page displays the homepage
* GET /

## /login
### This page displays the login form
* GET /login
* POST /login

## /signup
### This page displays the signup form
* GET /signup
* POST /signup

## /users
### This page displays user info, products listed, and the shopping cart
* GET /users/:id
* GET /users/:id/cart/:id
* POST /users/:id/cart/:id
* PUT /users/:id/cart/:id
* DELETE /users/:id/cart/:id

## /products
### This page displays products listed for sale by users
* GET /products/:id
* POST /products/:id
* PUT /products/:id
* DELETE /products/:id

## /comments
### This page displays a comment made for a product
* GET /comments/:id
* POST /comments/:id
* PUT /comments/:id
* DELETE /comments/:id
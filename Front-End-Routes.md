# User-facing routes
 
## `/log-in`
Login form page
* `GET /log-in`
* `POST /log-in`

 
## `/sign-up`
Signup form page
* `GET /sign-up`
* `POST /sign-up`


## `/businesses`
Businesses page displays all businesses, this page also shows ratings
* `GET /businesses`


Can click on business to go to specific business page, this page shows business, reviews, and ratings
* `GET /businesses/:businessId`


Can add, edit, or delete your own review of a business
* `POST /businesses/:businessId/reviews`
* `POST /businesses/:businessId/reviews/:reviewId/edit`
* `POST /businesses/:businessId/reviews/:reviewId/delete`


Can add, edit, or delete your own rating of a business
* `POST /businesses/:businessId/ratings`
* `POST /businesses/:businessId/ratings/:ratingId/edit`
* `POST /businesses/:businessId/ratings/:ratingId/delete`


## `/search`
Can search for businesses
* `GET /search/:searchTerm`







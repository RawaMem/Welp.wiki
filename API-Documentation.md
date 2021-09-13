# API-Routes

## `Reviews`
Can add, edit, or delete your own review of a business
* `POST /businesses/:businessId/reviews`
Add a review.

* `POST /businesses/:businessId/reviews/:reviewId/edit`
Edit a review.
* `POST /businesses/:businessId/reviews/:reviewId/delete`
Delete a review.

## `Businesses`
Can add, edit, or delete your own rating of a business
* `POST /businesses/:businessId/ratings`
Add a rating.

* `POST /businesses/:businessId/ratings/:ratingId/edit`
Edit a rating.

* `POST /businesses/:businessId/ratings/:ratingId/delete`
Delete a rating.


## `Search`
Can search for businesses
* `GET /search/val=:searchTerm`
Search for a business


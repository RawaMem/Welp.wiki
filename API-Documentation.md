# API-Routes

## `Reviews`
Can add, edit, or delete your own review of a business
* `POST /businesses/:businessId/reviews`
Add a review.

* `PUT /businesses/:businessId/reviews/:reviewId/edit`
Edit a review.
* `DELETE /businesses/:businessId/reviews/:reviewId/delete`
Delete a review.

## `Ratings`
Can add, edit, or delete your own rating of a business
* `POST /businesses/:businessId/ratings`
Add a rating.

* `PUT /businesses/:businessId/ratings/:ratingId/edit`
Edit a rating.

* `DELETE /businesses/:businessId/ratings/:ratingId/delete`
Delete a rating.


## `Search`
Can search for businesses
* `GET /search/val=:searchTerm`
Search for a business


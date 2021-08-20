# API Routes
Returns JSON and that will be used by the frontend routes for accessing the database from the backend

## Deleting a review
* A logged in user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
  * ```DELETE  /api/reviews/:id```

## Deleting a Collection
* A logged in user may delete one of their own collections, removing it from the list of visible collections without causing a refresh/redirect.
  * ```DELETE /api/collection/:id```

## Deleting a game in a collection
* A logged in user may delete a game from one of their own collections, removing it from the list of visible games in the collection without causing a refresh/redirect.
  * ```DELETE /api/collection/:collectionId/games/:gameId```
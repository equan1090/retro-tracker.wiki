# Routes that return an HTML page that the user can interact with

All pages will have navigation bar with register/login and logout buttons. Logged in users will see a link to their profile in the nav.

## ```/```
This page displays the home page. A logged in user should expect to see an overview of their collections and titles. A logged out user should expect to see a register and log in button.

* ```GET /```

## ```/register```
This page displays a registration form.
* ```GET /users/register```
* ```POST /users/register```


## ```/login```
This page displays a login form.
* ```GET /users/login```
* ```POST /users/login```

## ```/logout```
This displays a logout page
* ```GET /logout```
* ```POST /logout```


## ```/users/:id```
This will display the user's profile/home page
* ```GET /users/:id```


## ```/collections```
* ```GET /collections```
This will display all of the collections in the collections database table
* ```POST /collections```
This will create a new collection


## ```/collections/new```
This will display a form that the user can fill out to create a new collection
* ```GET /collections/new```


## ```/collections/:id```
* ```GET /collections/:id```
This will display the information on this collection
* ```PATCH /collections/:id```
This will update the name of the collection
* ```DELETE /collection/:id```
This will delete the collection itself


## ```/collections/:id/games```
* ```GET /collections/:id/games```
This will display all of the games in a collection
* ```POST /collections/:id/games```
This will add a game to a collection
* ```DELETE /collections/:id/games```
This will delete a game from a collections


## ```/games```
This will get all of the available games
* ```GET /games```

## ```/games/:id```
This will get all of the information about a game
* ```GET /games/:id```

## ```/games/:id/reviews```
This will show all reviews for a given game
* ```GET /games/:id/reviews```
This will create a review for a specific game
* ```POST /games/:id/reviews```


## ```/games/:id/reviews/new```
* ```GET /games/:id/reviews/new```
This will present a form to create a review

## ```/reviews/:id```
* ```GET /reviews/:id```
This will get a review with a given ID
* ```PATCH /reviews/:id```
This will edit a review with the given ID
* ```DELETE /reviews/:id```
This will delete a review with the given ID


## ```/reviews/:id/edit```
* ```GET /reviews/:id/edit```
This will present a form that will edit a review



TODO: Need to do all review pages


# Routes that return an HTML page that the user can interact with

All pages will have navigation bar with register/login and logout buttons. Logged in users will see a link to their profile in the nav.

## ```/```
This page displays the home page. A logged in user should expect to see an overview of their collections and titles. A logged out user should expect to see a register or log in button. 
* GET /

## ```/register```
This page displays a registration form.
* ```GET users/register```
* ```POST users/register```

## ```/login```
This page displays a login form.
* ```GET users/login```
* ```POST users/login```


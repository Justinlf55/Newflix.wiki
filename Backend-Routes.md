# HTML
* GET / StaticPagesController#root
   * root page of the entire app
# API 

## Users
* POST / api/users/ #create
   * sign up new user
* PATCH / api/users/:id #update
   * update existing user

## Session
* POST / api/session/ #create
   *login existing user
* DELETE / api/session/ #destroy
   *logout user

## Movies
* GET / api/movies/:id #show
* GET / api/movies/ #index

## TV Shows
* GET / api/tvshows/:id #show
* GET / api/tvshows/ #index

## Genres
* GET / api/genres/:id #show
* GET / api/genres/ #index



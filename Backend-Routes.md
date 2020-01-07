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
   * get movie with specified movie id 
* GET / api/movies/ #index
   * get all movies

## TV Shows
* GET / api/tvshows/:id #show
   * get tv show with specified tvshow id
* GET / api/tvshows/ #index
   * get all tv shows

## Genres
* GET / api/genres/:id #show
   * get all media for genre with specified genre id
* GET / api/genres/ #index
   * get list of genres



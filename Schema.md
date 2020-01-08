## Users

|   Col Name   | Data Type       |  Details | 
| ------------- |:-------------:| -----:| 
| id | integer | null: false | no|
| email     | string | null: false, unique: true | 
| password_digest | string     |   null: false | 
| session_token | string | null: false, unique: true | 
| timestamps | datetime | null: false | 

## Movies

|   Col Name   | Data Type       |  Details | 
| ------------- |:-------------:| -----:| 
| id | integer | null: false | no|
| title     | string | null: false | 
| rating | integer    |    | no |
| year | integer    |  null: false  | 
| image_url | string | null: false |
| timestamps | datetime | null: false | 

## TV shows (BONUS)

|   Col Name   | Data Type       |  Details | 
| ------------- |:-------------:| -----:| 
| id | integer | null: false | 
| title     | string | null: false | 
| genre      | string      |   null: false | 
| director | string     |   null: false | 
| rating | integer    |    | 
| year | integer    |  null: false  | 
| timestamps | datetime | null: false | 

## Genre Table

|   Col Name   | Data Type       |  Details | 
| ------------- |:-------------:| -----:| 
| id | integer | null: false | 
| name | string | null: false | 
| timestamps | datetime | null: false | 

## Movies_Genre Table

|   Col Name   | Data Type       |  Details | 
| ------------- |:-------------:| -----:| 
| id | integer | null: false | no|
| movie_id | integer | null: false | 
| genre_id | integer | null: false | 
| timestamps | datetime | null: false | 

## Watchlist Table

|   Col Name   | Data Type       |  Details | 
| ------------- |:-------------:| -----:| 
| id | integer | null: false | no|
| user_id | integer | null: false | 
| movie_id | integer | null: false | 
| timestamps | datetime | null: false | 
 
## TVShow_Genre Table (BONUS)

|   Col Name   | Data Type       |  Details | 
| ------------- |:-------------:| -----:| 
| id | integer | null: false | no|
| tvshow_id | integer | null: false | 
| timestamps | datetime | null: false | 



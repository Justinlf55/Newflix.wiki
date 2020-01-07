## Users

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| email     | string | null: false, unique: true | no |
| password_digest | string     |   null: false | no |
| session_token | string | null: false, unique: true | yes |
| timestamps | datetime | null: false | no |

## Movies

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| title     | string | null: false | yes |
| rating | integer    |    | no |
| year | integer    |  null: false  | no |
| timestamps | datetime | null: false | no |

## TV shows

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| title     | string | null: false | yes |
| genre      | string      |   null: false | no |
| director | string     |   null: false | no |
| rating | integer    |    | no |
| year | integer    |  null: false  | no |
| timestamps | datetime | null: false | no |

## Genre Table

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| name | string | null: false | yes |
| timestamps | datetime | null: false | no |

## Movies_Genre Table

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| movie_id | integer | null: false | no |
| tvshow_id | integer | null: false | no |
| timestamps | datetime | null: false | no |


 



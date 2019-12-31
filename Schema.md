## Users

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| email     | string | null: false, unique: true | no |
| username      | string      |   null: false, unique: true | yes |
| password_digest | string     |   null: false | no |
| session_token | string | null: false, unique: true | yes |

## Movies

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| title     | string | null: false | yes |
| genre      | string      |   null: false | no |
| rating | integer    |    | no |
| year | integer    |  null: false  | no |
| director_id | integer    |   null: false | no |

## TV shows

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| title     | string | null: false | yes |
| genre      | string      |   null: false | no |
| director | string     |   null: false | no |
| rating | integer    |    | no |
| year | integer    |  null: false  | no |
| director_id | integer    |   null: false | no |

## Actors/Directors

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| first_name    | string | null: false, unique | yes |
| last_name     | string      |   null: false | yes |




## Users

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| email     | string | null: false, unique | no |
| username      | string      |   null: false, unique | yes |
| password_digest | string     |   null: false | no |
| session_token | string | null: false, unique | yes |

## Movies

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| title     | string | null: false, unique | yes |
| genre      | string      |   null: false, unique | no |
| rating | integer    |    | no |
| year | integer    |  null: false  | no |
| director_id | integer    |   null: false | no |

## TV shows

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| title     | string | null: false, unique | yes |
| genre      | string      |   null: false, unique | no |
| director | string     |   null: false | no |
| rating | integer    |    | no |
| year | integer    |  null: false  | no |
| director_id | integer    |   null: false | no |

## Actors/Directors

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| id | integer | null: false | no|
| first_name    | string | null: false, unique | yes |
| last_name     | string      |   null: false, unique: true | yes |




## Users

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| email     | string | null: false, unique | no |
| username      | string      |   null: false, unique | yes |
| password_digest | string     |   null: false | no |
| session_token | string | null: false, unique | yes |

## Movies

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| title     | string | null: false, unique | yes |
| genre      | string      |   null: false, unique | no |
| director | string     |   null: false | no |

## TV shows

|   Col Name   | Data Type       |  Details | Add Index
| ------------- |:-------------:| -----:| ------: |
| title     | string | null: false, unique | yes |
| genre      | string      |   null: false, unique | no |
| director | string     |   null: false | no |
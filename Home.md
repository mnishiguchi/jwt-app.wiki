Welcome to the jwt-app wiki!

## app routes

| verb + path | description  | memo                                      |
| ----------- | ------------ | ----------------------------------------- |
| GET /       | landing page | switch contents based on logged-in status |
| GET /signup | signup form  |                                           |
| GET /login  | login form   |                                           |
| GET /logout | logout link  |                                           |

## api routes

| verb + path                | description | memo |
| -------------------------- | ----------- | ---- |
| POST /v1/user_registration | signup      |      |
| POST /v1/user_token        | login       |      |
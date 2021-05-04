## This web app uses the following API routes:

## /users
- `GET /:id` get user by Id
- `GET /mentors` get all mentors
- `GET /mentees` get all mentees
- `PUT /:id` edit user profile
- `DELETE /:id` delete user

## /requests
- `GET /:id` get all requests for the user
- `POST /create` create a new request
- `PUT /:id` update the request
- `DELETE /:id` delete request

## /search
- `GET /tags` get all tags and their associated mentors
- `GET /industries` get all industries and their associate mentors

## /session
- `GET /` log in the user
- `POST /` create a new user
- `DELETE /` log out the user

# Backend Routes

# HTML
- GET / StaticPagesController#root

# API

## users
- GET /api/users - returns user info and match percentage for User Search feature
- POST /api/users - sign up
- PATCH /api/users - update profile information

## session
- POST /api/session - log in
- DELETE /api/session - log out

## images
- GET /api/:user_id/images - retrieve image information
- POST /api/:user_id/images - upload a new image
- DELETE /api/:user_id/images - remove an image

## messages
- GET /api/:user_id/messages - retrieve all messages a user has received
- POST /api/:user_id/messages - send a message to another user


## questions
- GET /api/:user_id/questions - returns info on questions answered and unanswered
- POST / api/:user_id/responses - answer a question
- PATCH /api/:user_id/questions/question_id - change answer to a question


## hearts
- POST /api/hearts/:user_id - heart a user
- DELETE /api/hearts/:user_id - unheart a user
# Backend Routes

# HTML
- GET / StaticPagesController#root

# API

## users
- GET /api/users - returns user info and match percentage for User Search feature
- POST /api/users - sign up

## session
- POST /api/session - log in
- DELETE /api/session - log out

## hearts
- POST /api/hearts/:user_id - heart a user
- DELETE /api/hearts/:user_id - unheart a user

## questions
- GET /api/:user_id/questions - returns info on questions answered and unanswered
- POST / api/:user_id/questions - answer a question
- PATCH /api/:user_id/questions/question_id - change answer to a question
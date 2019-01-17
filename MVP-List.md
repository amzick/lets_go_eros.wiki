# MVP List

## 1. New Account creation, login, and guest / demo login

- Account creation mirrors OKCupids 'onboarding' process. OKCupids onboarding asks 15 questions, but I would like to replace these with something different - see part 5.
- Users have a profile with a profile picture, summary, and other details
- Users can update profile

## 2. A production README

## 3. Hosting on Heroku

## 4. Personality Questions

- Users will have random questions pop up on their profile to answer at any time and can assign an importance (from not at all to deal breaker). Answering a question will generate a new one, and if none are left a message will display that. 
- The questions will be split into categories, for use in the algorithm.
- Questions will have 5 values mapped linearly to the category, and all questions will have the same mapping. For example, questions of a political nature might mean answer 1 is left-leaning and the answers shift right until answer 5 is the most right leaning.
- **Bonus**: Users can set question responses to private. These will still inform the algorithm but other users can't see the response

## 5. Match percentages based on question answers

- I'm thinking my algorithm will be something like:
* 
-
-

## 6. Browse and search other users by location and other search criteria

- Default search will return users sorted by match percentage then proximity 
- User further filter results by tags (age, height, race, looking for)
- User can 

## 7. 'Hearting' and Messaging

- Every user will have a hollow 'heart' icon on their picture; similar to a like, a user can 'heart' this other user by clicking the 'heart'. The user then adds the 'hearted' user to their 'crushes' collection (like favorites)
- The hearted user will be informed that they have an 'admirer' and will be able to view all their admirers.
- If an admirer 'hearts' a crush back, they will be able to message each other. Mutual hearts will be called 'matches' for both users

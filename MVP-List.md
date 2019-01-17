# MVP List

## 1. New Account creation, login, and guest / demo login

- Account creation mirrors OKCupids 'onboarding' process. OKCupids onboarding asks 15 questions, but I would like to replace these with something different - see part 5. OKCupid seems to regard these as 'core' questions and they aren't a part of the general question base.
- Users have a profile with a profile picture, summary, and other details
- Users can update profile

## 2. A production README

## 3. Hosting on Heroku

## 4. Personality Questions

- Users will have random questions pop up on their profile to answer at any time and can assign an importance (from not at all to deal breaker). Answering a question will generate a new one, and if none are left a message will display that. 
- Users can re-answer questions.
- The questions will be split into categories, for use in the algorithm.
- Answers will have values mapped linearly to the category. For example, questions of a political nature might mean answer 1 is left-leaning and the answers shift right until answer 5 is the most right leaning.
- **Bonus**: Users can set question responses to private. These will still inform the algorithm but other users can't see the response
- **Bonus**: Users can 'explain' their answer to a question with a text field.

## 5. Match percentages based on question answers

- I'm thinking my algorithm will be something like:
   * Questions that both users have answered will be weighed at 50% of the total match percentage based on the average 
     differential of the answers.
   * Questions that each user has answered but the other hasn't will create a personality profile for the user (based on 
     the question categories). These categories will be weighed at 30% of the total match percentage.
   * The onboarding process will ask the user to choose which love languages (https://www.5lovelanguages.com/) they most 
     enjoy receiving and which they enjoy performing. This would be a checkbox poll and the user could select multiple.
     The comparison of users love languages would account for the final 20% of the match percentage.
- Match will be scaled from 0 - 100 and presented as a 'percentage'. 
- If a user is viewing another users profile, a graphic will tell you how many questions you agree on, disagree on, and 'find out'. The match percentage will be displayed at the top of the profile. Note that user A's match percentage with user B might not be user B's match percentage with user A, as they may have weighed questions differently.

## 6. Browse and search other users by location and other search criteria

- Default search will return users sorted by match percentage then proximity 
- User further filter results by tags (age, height, race, looking for)
- User can 

## 7. 'Hearting' and Messaging

- Every user will have a hollow 'heart' icon next their picture; similar to a like, a user can 'heart' this other user by clicking the 'heart'. The user then adds the 'hearted' user to their 'crushes' collection (like favorites)
- The hearted user will be informed that they have an 'admirer' and will be able to view all their admirers.
- If an admirer 'hearts' a crush back, they will be able to message each other. Mutual hearts will be called 'matches' for both users
- **Bonus**: A user will have a 'broken heart' icon so a user can 'skip' a user and remove them from the match pool.

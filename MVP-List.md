# MVP List

## 1. New Account creation, login, and guest / demo login

- Account creation mirrors OKCupids 'onboarding' process.
- Users have a profile with a profile picture, summary, and other details
- Users can update profile

## 2. A production README

## 3. Hosting on Heroku

## 4. Personality Questions

- Users will have random questions pop up on their profile to answer at any time and can assign an importance.
- The questions will be split into categories, for use in the algorithm.
- Answers will have point values mapped linearly to the category.
- **Bonus**: Users can set question responses to private.that still inform the algorithm but other users can't see the response
- **Bonus**: Users can 'explain' their answer to a question with a text field.

## 5. Match percentages based on question answers

- The algorithm will have three parts:
   * Questions that both users have answered will be weighed at 50% of the total match percentage based on the average 
     differential of the answers.
   * Questions that each user has answered but the other hasn't will create a personality profile for the user (based on 
     the question categories). These categories will be weighed at 30% of the total match percentage.
   * Love language compatibility will account for the final 20% of the total match percentage.
- Match will be scaled from 0 - 100 and presented as a 'percentage'. 
- A user viewing another user's profile will see how many questions they have agreed on, disagreed about, or need more discussion.

## 6. Browse and search other users by location and other search criteria

- Default search will return users sorted by match percentage then proximity 
- User further filter results by tags (age, height, race, looking for)
- Users can't search by username.

## 7. 'Hearting' and Messaging

- Users can 'heart' another user which adds them to the user's 'crushes' (similar to favoriting).
- The hearted user will be informed that they have an 'admirer' and will be able to view all their admirers.
- If an admirer 'hearts' a crush back, they will become 'matches' and be able to message each other.
- **Bonus**: A user will have a 'broken heart' icon so a user can 'skip' a user and remove them from the match pool.

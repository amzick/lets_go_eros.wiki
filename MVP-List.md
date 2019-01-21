# MVP List

## 1. Hosting on Heroku (01/22/19)

## 2. New Account creation, login, and guest / demo login (01/23/19, 2 days)

- Account creation mirrors OKCupids 'onboarding' process, which asks several core questions (first name, gender, looking for, zip code, love languages).
- Users have a profile with a profile picture, summary, and other details
- Users can update profile

## 3. Personality Questions (01/25/19, 1.5 days)

- Users can navigate to a questions page to answer questions at any time and can assign an importance.
- The questions will be split into categories, for use in the algorithm.
- Answers will have point values mapped linearly to the category.
- **Bonus**: Users can set question responses to private.that still inform the algorithm but other users can't see the response
- **Bonus**: Users can 'explain' their answer to a question with a text field.

## 4. Browse and search other users by location and other search criteria (01/27/19, 2 days)

- Default search will return users sorted by match percentage then proximity 
- User further filter results by tags (age, height, race, looking for)
- Users can't search by username.

## 5. Messaging (01/29/19, 1.5 day)

- Any user can message any other user.
- Users receive a 'notification' when they are messaged.

**Bonus**: Block users
**Bonus**: Chat

## 6. Match percentages based on question answers (01/31/19, 3 days)

- The algorithm will have three parts to rate a match on a scale of 0-100, displayed as a percentage:
   * Questions that both users have answered will be weighed at 50% of the total match percentage based on the average 
     differential of the answers.
   * Questions that each user has answered but the other hasn't will create a personality profile for the user (based on 
     the question categories). These categories will be weighed at 30% of the total match percentage.
   * Love language compatibility will account for the final 20% of the total match percentage.
- Users can designate questions on a scale of 'importance' that weighs the question more or less heavily in the algorithm. 
- A user viewing another user's profile will see how many questions they have agreed on, disagreed about, or need more discussion.

## 7. A production README (02/01/19, .5 day)

# Bonus Features

## 8. Hearts

- Users can 'heart' another user to add them to their 'crushes'.
- Users will be informed they have an 'admirer' if someone 'hearts' them.
- If a user 'hearts' an 'admirer' back, they will be 'matched'.
- **Bonus** Only 'matched' users can message each other.

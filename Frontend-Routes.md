# Frontend Routes

Components:
- Root
   - App
     - NavBar
     - (App Routes)
     - Footer


App Routes:
- /
  - Splash
- /login
  - SessionForm
- /home
  - Matches
    - ProfileTileComponent
- profile/:userId
  - ProfileComponent
     - ImageComponent
     - HeartComponent
     - SummaryComponent
- profile/:userId/questions
  - CompareProfileComponent
      - IssuesComponent
         - ProfileComparisonComponent
         - DisputeComponent
           - AgreeComponent
           - DisagreeComponent
           - FindOutComponent
      - QuestionsComponent
         - QuestionItemComponent
         - QuestionItemComponent

- /match
  - FilterComponent
  - SearchComponent
     - ProfileTileComponent
- /messages
  - MessagesComponent
     - MessageItems

     
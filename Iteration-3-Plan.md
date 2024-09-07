# KU Polls Iteration 3 Plan
Duration: 2-9-2024 - 8-9-2024

Author:  Teerapat Trepopsakulsin     
Revised: 7-9-2024

## Goal
To implement an authentication system and improve the model class quality.

## Milestone
1. The authentication system and users voting behavior are working.
2. The Vote model is implemented.

## Features
1. A visitor must authenticate (log in) in order to submit a vote or change his vote(s).
2. An authenticated user gets only 1 vote per poll.
3. A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
4. If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected.
5. When a user submits a vote there is visual confirmation of his vote.
6. A visitor can log in and log out.
7. A link for “Login” or “Logout” is shown on all web pages.

## Acceptance Criteria
1. Demo users should be able to log in or log out from any page.
2. Users can only submit 1 vote per poll but can change it anytime before the end date.
3. Text appears in the app showing the current vote.
4. Log messages appear in the console when users log in, log out, or submit a vote.
5. All unit tests are passed.
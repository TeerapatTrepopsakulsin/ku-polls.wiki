# KU Polls Iteration 2 Plan
Duration: 26-8-2024 - 1-9-2024

Author:  Teerapat Trepopsakulsin     
Revised: 1-9-2024

## Goal
To add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.    
And externalize data for security and portability.

## Milestone
1. The app has a worked link that navigates visitors correctly.
2. Visitors are redirected correctly when visiting unavailable pages.
3. Each poll has its status.

## Features
1. New end_date attribute in the Question class representing the ending date for voting.
2. The Default value for the pub_date, which is the current date and time.
3. Redirect visitors who navigate directly to a poll detail page when voting is not allowed to the polls index and show an error message on the index page.
4. Navigation Improvements.

## Acceptance Criteria
1. All tests are passed.
2. Views do not directly test the value of question.pub_date.
3. ”/” redirected to “/polls/”.
4. The polls index page shows the poll status.
5. The polls detail page and results page have “Back to Index”.
6. Has a link to view poll results without voting.
7. Cannot vote on closed poll, even using URL bar or HTTP client app.
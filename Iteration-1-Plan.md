# KU Polls Iteration 1 Plan
Duration: 19-8-2024 - 25-8-2024

Author:  Teerapat Trepopsakulsin     
Revised: 25-8-2024

## Goal
To learn the fundamentals of creating a web application using Django and create a basic polls application with main features that can be applied and improved in future iteration.

## Milestone
1. The app displays a list of active poll questions and detail pages with the choices available for each question.
2. Visitors can select and submit a choice ("vote") for a poll question.
3. The app correctly shows the total "votes" for each choice in each poll. The results are persistent across app restarts.

## Features
1. Display a list of poll questions with multiple choices.
2. Visitors can select a poll question and select (“vote”) for a choice. His vote is added to the total for that choice.
3. Visitors can see the total votes for each choice in a poll.
4. Each poll has a publication date (start date) & is visible only on or after this date.
5. Poll questions and choices can be added or changed using the admin interface.

## Acceptance Criteria
1. Polls index page shows a list of recent available polls ordered by the published date.
2. Visitors can select a poll and submit a vote for a choice, and their vote is counted correctly.
3. Visitors can see the total votes for each choice in a poll.
4. All navigation links work correctly.
5. Code has at least 5 unit tests and all are pass.
6. The app has no problem running and contains 2 poll questions with multiple choices.
7. All work is checked in, reviewed, and committed to Github.
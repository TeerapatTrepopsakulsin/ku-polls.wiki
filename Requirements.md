# KU Polls Requirements

Author:  Teerapat Trepopsakulsin     
Revised: 21-8-2024

## Functional
1. Poll or survey questions have multiple choices, with the respondent choosing one. Each poll question should have *its own specific start and end date* (the polling period). If not specified then a poll remains open indefinitely.
2. Authenticated users can submit a response to any poll question during the polling period.
3. A user should revisit a poll page to view his/her response and should change it during the polling period.
4. No responses or changes to a response are allowed after a poll's end date.
5. Poll questions are not visible before a poll's starting date.
6. Anyone can view the results of a poll question at any time after the starting date, but only authorized users can vote for a poll. 
7. Voting may be restricted to people with a KU login.

## Non-functional
1. Written in Python
2. Uses the Django web framework
3. The application will be portable with a simple installation procedure. Can be installed and run on Windows, Linux, or MacOS.
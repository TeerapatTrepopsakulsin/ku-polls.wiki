# KU Polls Requirements

Author:  Teerapat Trepopsakulsin     
Revised: 16-9-2024

## Functional
1. Poll or survey questions have multiple choices. Each poll question should have *its own specific start and end date* (the polling period). If not specified then a poll remains open indefinitely.
2. Each user can only have one vote per poll.
3. Authenticated users can submit their votes to any poll question during the polling period.
4. A user should revisit a poll page to view his/her response and should be able to change it during the polling period.
5. No responses or changes to a response are allowed after a poll's end date.
6. Poll questions are not visible before a poll's starting date.
7. Anyone can view the results of a poll question at any time after the starting date, but only authorized users can view the poll detail page and vote for a poll.
8. Visitors can sign up and become authenticated users.

## Non-functional
1. Written in Python
2. Uses the Django web framework
3. The application will be portable with a simple installation procedure. Can be installed and run on Windows, Linux, or MacOS.
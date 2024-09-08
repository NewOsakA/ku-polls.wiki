# KU Polls Iteration 3 Plan
## Goal
Enhance the KU Polls system by adding user authentication for voting, ensuring a seamless user experience with consistent login/logout links and feedback after voting, and incorporating event logging to track key actions more effectively.

## Milestone
1. Voting required for User Authentication.
2. Visual confirmation of votes.
3. Consistent login/logout links is shown on all pages.
4. Logging for login, logout, vote submission, or failed login attempts.

## Features
* Require user authentication for voting or modifying votes.
* Enable users to change their votes during the voting period, with their previous vote shown upon returning.
* Show a confirmation message after a vote is submitted.
* Ensure "Login" and "Logout" links are consistently placed across all pages.
* Log key events like login, logout, failed login attempts, and vote submissions.

## Acceptance Criteria
* Only authenticated users are allowed to vote or modify their votes.
* Users can view and change their previous vote during the voting period.
* A visual confirmation is shown after vote submission.
* Login/logout links are consistently displayed on all pages.
* Event logging tracks important user actions, recording IP addresses for logins/logouts and user details for vote submissions.
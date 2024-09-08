## Requirements

1. Users can register, log in, and log out.
2. Users can vote on available poll questions through the user interface.
3. Users can view the number of votes for each poll option after voting.
4. Users can add or delete poll questions via the user interface.
5. Admins can add, edit, or delete poll questions using the admin interface.
6. The system should display a message if a user tries to access a poll detail page when the poll is not available.
7. Users visiting the base URL of the website should be redirected to the polls index page.
8. Users will be redirected to polls index with an error message if voting is not allowed.
9. Users will receive an error message if they attempt to vote on a closed poll.
10. Users Authentication is required to submit or change a vote.
11. Users can change their vote during the polling period, with the previously selected choice displayed.
12. Login and logout links are consistently displayed on all pages.
13. Users receive a message after successfully submitting or changing the vote.

## Non-Functional Requirements

1. Admin can separate sensitive configuration data from the source code.
2. Configuration data externalized using python-decouple.
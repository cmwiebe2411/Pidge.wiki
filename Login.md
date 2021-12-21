# Preconditions
User already has a created account
# Main Flow
User logs in[S1] and user is taken to home page
# Sub-flows
* [S1]: User inputs username and password and clicks login[E1]
# Error flows
* [E1]: User is informed either the username or password is incorrect
# Acceptance Scenarios
## Scenario 1
User inputs already existing username and the correct password and clicks login and is taken to the home page
## Scenario 2
User inputs a username that does not exist and a password and clicks login and an error message is displayed that either the username or password is incorrect
## Scenario 3
User inputs a username that does exist but an incorrect password and clicks login and an error message is displayed that either the username or password is incorrect
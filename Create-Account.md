# Pre-conditions
None
# Main Flow
User will select create account[S1] and a success message will appear after account is successfully created.
# Sub-flows
* [S1]: User will input a username[E1], a password, repeat password[E2], and email[E3] and click Sign Up
# Error flows
* [E1]: User is informed that the username is already taken
* [E2]: User is informed that the repeat password is different from first password
* [E3]: User is informed that the email is already taken
# Acceptance Scenarios
## Scenario 1
User clicks create account, inputs username, password, repeat password, and email and clicks sign up and user is taken to home page and message is displayed that account was created successfully.
## Scenario 2
User clicks create account, inputs username and error message appears underneath username box says username is already taken.
## Scenario 3
User clicks create account, inputs username, password, and repeat password and error message appears underneath repeat password box and says repeat password does not meat original
## Scenario 4
User clicks create account, inputs username, password, repeat password, and email and an error message appears underneath email box and says email is already taken

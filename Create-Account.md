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

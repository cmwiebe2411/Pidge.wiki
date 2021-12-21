# Preconditions
User is logged in and on the home page and there are at least 3 created users
# Main flow
User selects create group[S1], inputs necessary information, and success message is displayed saying group was created successfully
# Sub-flows
* [S1]: User inputs group name and adds users to group by username[S2] and clicks create group
* [S2]: User can use search bar to lookup username[S3] and click on desired user[E1] and desired user is added to group list of potential group members with the creating user already in the list
* [S3]: If user searches for a user already in the group, a user that does not exist, or their own username, the user will get an empty search
# Error flows
* [E1]: You have reached the group member limit
# Acceptance Scenarios
## Scenario 1
User selects create group, inputs group name, adds 2 existing user, and selects create group and is taken back to the home page and a success message is outputted and the group appears in the user's group list
## Scenario 2
User selects create group, inputs group name, adds 101 users and an error message is displayed saying they have reached the group member limit


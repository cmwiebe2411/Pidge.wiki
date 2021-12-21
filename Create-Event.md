# Preconditions
User is logged in and at least one group is created and user is on the home page
# Main Flow
User selects create event icon[S1], inputs event information, and user is taken back to home page with success message
# Sub-flows
* [S1]: User inputs event name, inputs start time[E1], either checks no end time or inputs end time[E2], inputs location (optional), inputs note (optional) and selects create event
# Error Flows
* [E1]: User is notified that start time overlaps with another event or user is notified that start time is invalid
* [E2]: User is notified that end time is before start time or user is notified that end time is invalid
# Acceptance Scenarios
## Scenario 1
User selects create event icon, inputs event name, inputs valid start time, inputs valid end time, inputs location, inputs note, and selects create event and user is taken back to the home page and event appears on their calendar and a success message is outputted informing the user that their event was created successfully
## Scenario 2
User selects create event icon, inputs event name, inputs start time that overlaps with another created event and an error message appears saying this start time overlaps with another created event
## Scenario 3
User selects create event icon, inputs event name, inputs a valid start time, inputs invalid end time and an error message appears saying the end time is invalid
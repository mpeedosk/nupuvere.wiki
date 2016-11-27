##Use case 7: Hiding an existing exercise
### Primary actor: 
Admin
### Preconditions:
1. User has logged in to the web page
2. System has displayed administrative view
3. The chosen exercise is visible

### Postconditions:
1. User has successfully hidden a chosen exercise from the registered and unregistered users(students)
2. System has added an informational tag to the exercise in the admin view that it is hidden

### Main success scenario:
1. User chooses exercise view on the menu [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/admin%20-%20%C3%BClesanded?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
2. System displays the exercise view page with a list of all the inserted exercises
3. User chooses the exercise to be hidden
4. System hides the exercise and its information
7. System displays a tag next to the exercise that it is hidden and informs the user that the action was successful

### Functional requirements covered:
* 3. Admin has to be able to hide existing exercises 
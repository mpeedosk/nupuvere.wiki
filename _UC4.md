##Use case 4: Updating an existing exercise
### Primary actor: 
Admin
### Preconditions:
1. User has logged in to the web page
2. System has displayed administrative view

### Postconditions:
1. User has successfully updated a new exercise to the system
2. System has saved all of the updated data to the database

### Main success scenario:
1. User chooses Exercise view on the menu - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/admin%20-%20%C3%BClesanded?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
2. System displays the exercise view page with a list of all the inserted exercises
3. User chooses the exercise to be updated
4. System displays the chosen exercise with the insertion fields - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/%C3%9Clesande+lisamine+-+tekstiline+numbriline?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
5. User makes desired changes
6. User confirms his changes and system saves the exercise to the database
7. System displays a message to the user that the exercise has been successfully updated

### Exceptions:
**6.a User does not confirm the changes**<br>
6.a.1 System does not update the data<br>

### Functional requirements covered:
* 2. Admin has to be able to update existing exercises 
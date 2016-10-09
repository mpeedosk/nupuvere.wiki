##Use case 5: Deleting an existing exercise
### Primary actor: 
Admin
### Preconditions:
1. User has logged in to the web page
2. System has displayed administrative view

### Postconditions:
1. User has successfully deleted a chosen exercise
2. System has removed all of the exercise information from the database

### Main success scenario:
1. User chooses exercise view on the menu - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/admin%20-%20%C3%BClesanded?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
2. System displays the exercise view page with a list of all the inserted exercises
3. User chooses the exercise to be deleted
4. System displays the confirmation dialogue
5. User confirms his decision to delete the exercise
6. System deletes the exercise and its information from the database
7. System displays a message to the user that the exercise has been successfully deleted

### Alternatives:
**5.a User does not confirm his decision to delete the exercise<br>**
5.a.1 System keeps the exercise in the database and user stays in the exercise view 

### Functional requirements covered:
* 4. Admin has to be able to delete an existing exercise
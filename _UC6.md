## Use case 6: Logging in to the webpage
### Primary actor: 
Registered user or admin
### Precondition: 
1. User has opened the home page
2. System has displayed a home page with log in form

### Success postconditions: 
1. System redirects user logged in home page view 
2. User is logged in

### Main success scenario:
1. User fills in the blanks with the following information: - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/Esileht?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
a) Username or email address
b) Password
2. User clicks log in or presses enter key
3. System accepts input data and validates it
4. System redirects user to the logged in home page view - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/Esileht%20sisselogitud?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)

### Exeptions:
2. User tries to log in with invalid data<br>
2.1 System prompts user with a message to correct his mistakes<br>
2.2 User closes the pop-up<br>
2.3 Steps 2.1 and 2.2 will be repeated until logging in is successful or [use case 15](https://github.com/mpeedosk/nupuvere/wiki/_UC15) is triggered<br>

###1. Functional requirements covered:
* 12. The system has to allow registered user to log in
* 6. Admin has to be able to log in to the system with his information
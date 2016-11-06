##Use case: Adding a new exercise
### Primary actor: 
Admin
### Preconditions:
1. User has logged in to the web page
2. System has displayed administrative view

### Postconditions:
1. User has successfully added a new exercise to the system
2. System has saved all of the inserted data to the database

### Main success scenario:
1. User chooses Exercise view from the menu - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/admin%20-%20%C3%BClesanded?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
2. System displays the exercise view page with a list of all the inserted exercises and displays links to add new ones
3. User chooses "Textual/Numeric" exercise to be added
4. System displays the exercise insertion page - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/%C3%9Clesande+lisamine+-+tekstiline+numbriline?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
5. User enters the following information to the correspondent fields:
  * Title
  * Exercise author
  * Content
  * Exercise solution
  * Hint
  * Exercise answer(s)
  * Category
  * Age group
  * Difficulty level
6. User confirms his choices and system saves the exercise to the database
7. System displays a message to the user that the exercise has been successfully added

### Alternatives:
**3.a User chooses "Multiple choices" exercise to be added** - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/%C3%9Clesande%20lisamine%20-%20valik%20%C3%BCks%20%C3%B5ige?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)  <br> 
3.a.1 User adds desired amount of answers to choose from <br>
3.a.2 User selects the correct answer from the added answers <br>
USECASE WILL CONTINUE::..... 
**3.b User chooses "Multiple correct choices" exercise to be added** - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/%C3%9Clesande%20lisamine%20-%20valik%20mitu%20%C3%B5iget?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae) _*Will be implemented in 4th iteration_<br>
3.b.1 User adds desired amount of answers to choose from <br>
3.b.2 User selects correct answers form the added answers <br>

**3.c User chooses "Ordering" exercise** - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/%C3%9Clesande%20lisamine%20-%20j%C3%A4rjestamine?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)  _*Will be implemented in 4th iteration_<br>
3.b.1 User adds desired amount of answers to choose from<br>
3.b.2 User orders the added answers<br>

**5.a User chooses to add pictures to the exercise content**<br>
5.a.1 User clicks on the picture upload icon on text editor box<br>
5.a.1.1 User chooses a picture source from his local file system to be uploaded<br>
5.a.1.2 User can add picture description<br>
5.a.1.3 User can add desired picture dimensions<br>
5.a.1.4 User can select caption option<br>
5.a.1.5 User click OK button
5.a.2 System uploads the picture<br>
5.a.3 User can type the picture caption to the caption area of the picture<br>
5.a.4 Steps 5.a.1-5.a.3 will be repeated if user chooses to add more than 1 picture<br>
5.a.6 Main success scenario continues from the step 6

**5.b User chooses to add pictures to the exercise solution**<br>
5.b.1 User clicks on the picture upload icon on text editor box<br>
5.b.1.1 User chooses a picture source from his local file system to be uploaded<br>
5.b.1.2 User can add picture description<br>
5.b.1.3 User can add desired picture dimensions<br>
5.b.1.4 User can select caption option<br>
5.b.1.5 User click OK button
5.b.2 System uploads the picture<br>
5.b.3 User can type the picture caption to the caption area of the picture<br>
5.b.4 Steps 5.b.1-5.b.3 will be repeated if user chooses to add more than 1 picture<br>
5.b.6 Main success scenario continues from the step 6

**5.c User chooses to add pictures to the exercise hint**<br>
5.c.1 User clicks on the picture upload icon on text editor box<br>
5.c.1.1 User chooses a picture source from his local file system to be uploaded<br>
5.c.1.2 User can add picture description<br>
5.c.1.3 User can add desired picture dimensions<br>
5.c.1.4 User can select caption option<br>
5.c.1.5 User click OK button
5.c.2 System uploads the picture<br>
5.c.3 User can type the picture caption to the caption area of the picture<br>
5.c.4 Steps 5.c.1-5.c.3 will be repeated if user chooses to add more than 1 picture<br>
5.c.6 Main success scenario continues from the step 6

**5.d User chooses to add additional resources to the exercise**<br>
5.d.1 User enters additional resources to the correspondent field <br>
5.d.2 Main success scenario continues from the step 6

###Exceptions:
**5.a User does not fill in all of the mandatory insertion fields**<br>
5.a.1 System reminds user to fill in all of the fields<br>

### Functional requirements covered:
* 1. Admin has to be able to enter new exercises to the system 

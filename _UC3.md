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
1. User chooses Exercise view on the menu
2. System displays the exercise view page with a list of all the inserted exercises and displays buttons to add new ones
3. User chooses "Textual/Numeric" exercise to be added
4. System displays the exercise insertion page
5. User enters exercise title and content to the correspondent insertion fields
6. User selects the correspondent category and age group of the exercise
7. User enters the correct answer, exercise author and the keywords to the correspondent insertion fields
8. User selects the correspondent difficulty level of the exercise
9. User confirms his choices and system saves the exercise to the database
10. System displays a message to the user that the exercise has been successfully added

### Alternatives:
**3.a User chooses "Multiple choices" exercise to be added**<br>
3.a.7.1 User adds desired amount of answers to choose from <br>
3.a.7.2 Admin selects the correct answer form the added exercises <br>

**3.b User chooses "Multiple correct choices" exercise to be added** <br>
3.b.7.1 User adds desired amount of answers to choose from <br>
3.b.7.2 User selects correct answers form the added exercises <br>

**3.c User chooses "Ordering" exercise**<br>
3.b.7.1 User adds desired amount of answers to choose from<br>
3.b.7.2 User orders the added answers<br>

**9.a User chooses to add pictures to the exercise before confirmation**<br>
9.a.1 User click on the picture upload button
9.a.2 User chooses a picture from his local file system to be uploaded
9.a.3 System uploads the picture
9.a.4 User enters the subtitle to the picture in the correspondent field
9.a.5 Steps 9.a.1-9.a.4 will be repeated if user chooses to add more than 1 picture
9.a.6 User confirms his choices and system saves the exercise data to the database


**9.b User chooses to add additional resources to the exercise before confirmation**<br>
9.b.1 User enters additional resources to the correspondent field 
9.b.2 User confirms his choices and system saves the exercise data to the database

### Functional requirements covered:
* 1. Admin has to be able to enter new exercises to the system 

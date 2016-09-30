##Use case: Adding a new exercise
### Primary actor: 
Admin
### Preconditions:
1. Admin has logged in to the web page
2. System has displayed administrative view

### Postconditions:
1. Admin has successfully added a new exercise to the system
2. System has saved all of the inserted data to the database

### Main success scenario:
1. Admin chooses Exercise view on the menu
2. System displays a new page with lastly inserted exercises' information and displays buttons to add new ones
3. Admin chooses "Textual/Numeric" exercise to be added
4. System displays the exercise insertion page
5. User enters exercise title and content to the correspondent insertion fields
6. User selects the correspondent category of the exercise
7. User enters the correct answer to the correspondent insertion field
8. User selects the correspondent difficulty level of the exercise

### Alternatives:
**3.a Admin chooses "Multiple choices" exercise to be added**<br>
3.a.7.1 User adds desired amount of answers to choose from <br>
3.a.7.2 User selects the correct answer form the added exercises <br>

**3.b Admin chooses "Multiple correct choices" exercise to be added** <br>
3.b.7.1 User adds desired amount of answers to choose from <br>
3.b.7.2 User selects correct answers form the added exercises <br>

**3.c Admin chooses "Ordering" exercise**<br>
3.b.7.1 User adds desired amount of answers to choose from<br>
3.b.7.2 User orders the added answers<br>

### Exceptions:
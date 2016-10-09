##Use case: Registered user sees which exercises he has solved
### Primary actor:
Registered user

### Preconditions:
1. User has opened homepage
2. User has logged in
3. User has solved at least one exercise

### Postconditions: 
1. Exercise list is displayed
2. Exercises which user has solved are displayed as ticked

### Main success scenario:
1. User selects desired topic from the main menu
2. System displays user a drop-down menu with age selection options
3. User selects desired age group
4. System displays exercise difficulty selection page with a list of exercises 
5. Users distinguishes exercises that he has solved by seeing a tick in front of the exercises that he has solved
	
### Exceptions:
**User will be unable to see ticks if:**<br>
1. Solved exercise is not ticked, because of database error <br>
2. Solved exercise is not visible, because the exercise has been deleted from the database

### Functional requirements covered:

* 16. User (and unregistered user) have to be able to choose exercises from different categories

### Related issues:
* [Create authentication system](../issues/17)
* [Implement solved exercise tracking](../issues/18)
* [Add database support](../issues/19)
* [basic html view](../issues/23)
* [Enter some example exercises to database for testing purposes](../issues/13)
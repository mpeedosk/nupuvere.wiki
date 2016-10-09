##Use case: Registered user sees which exercises he has solved
### Primary actor:
Registered user

### Preconditions:
1. User has opened homepage
2. User has logged in
3. User has solved at least one exercise

### Postconditions: 
1. Exercise list is displayed
2. Exercises which user has solved are displayed as green - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/Copy%20of%20%C3%9Clesande%20taseme%20valimine%20sisselogimata%20kasutaja?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)

### Main success scenario:
1. User selects desired topic from the main menu - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/Esileht?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
2. System displays user a drop-down menu with age selection options
3. User selects desired age group
4. System displays exercise difficulty selection page with a list of exercises 
5. Users distinguishes exercises that he has solved by seeing a green background around exercises that he has solved  - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/Copy%20of%20%C3%9Clesande%20taseme%20valimine%20sisselogimata%20kasutaja?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
	

### Functional requirements covered:

* 16. User (and unregistered user) have to be able to choose exercises from different categories

### Related issues:
* [Create authentication system](../issues/17)
* [Implement solved exercise tracking](../issues/18)
* [Add database support](../issues/19)
* [basic html view](../issues/23)
* [Enter some example exercises to database for testing purposes](../issues/13)

## Use case: User chooses an exercise to be solved
### Primary actor:
User(Registered or unregistered)

### Preconditions:
1. Exercises have been entered to the database
2. User has opened the homepage

### Postconditions:
System has displayed desired detailed exercise to the user

### Main success scenario:
1. User selects desired topic from the main menu - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/Esileht?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
2. System displays a drop-down menu for age group selection
3. User selects the desired age group
4. System displays the difficulty selection page with different exercise names list - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/Copy%20of%20%C3%9Clesande%20taseme%20valimine%20sisselogimata%20kasutaja?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)
4. User selects exercise from the desired list
5. System displays the selected exercise to the user in detail - [mockup](https://nupuvere.mybalsamiq.com/projects/nupuvere/prototype/%C3%9Clesanne%20-%20tekst?key=03b291064cf7d9efa7d4c94057c6dd7d87d9c6ae)

### Exceptions:
**1.a There are no exercises in a selected age group**<br>
1.a.1 System displays a correspondent message to the user<br>

**1.b There are no exercises in a desired difficulty level**<br>
1.b.1 System displays a correspondent message to the user<br>

### Functional requirements covered:
* 15. User (and unregistered user) have to be able to choose exercises from different categories
* 11. Registered and unregistered users have to be able to see exercises content.

### Related issues:
* [Implement adding new exercises](../issues/22)
* [Basic html view](../issues/23)
* [home page menu structure to do](../issues/14)
* [Add database support ](../issues/19)

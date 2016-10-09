
## Use case: User chooses an exercise to be solved
### Primary actor:
User(Registered or unregistered)

### Preconditions:
1. Exercises have been entered to the database
2. User has opened the homepage

### Postconditions:
1. System has displayed desired detailed exercise to the user

### Main success scenario:
1. User selects desired topic from the main menu
2. System displays a drop-down menu for age group selection
3. User selects the desired age group
4. System displays the difficulty selection page with different exercise names list
4. User selects exercise from the desired list
5. System displays the selected exercise to the user in detail

### Exceptions:
1. If there are no exercises in a selected age group, system displays following message to the user: "No exercises have been added to this age group."
2. If there are no exercises in a desired difficulty level, system displays a following message to the user: "No exercises in this difficulty."

### Functional requirements covered:
* 15. User (and unregistered user) have to be able to choose exercises from different categories
* 11. Registered and unregistered users have to be able to see exercises content.

### Related issues:
* [Implement adding new exercises](../issues/22)
* [Basic html view](../issues/23)
* [home page menu structure to do](../issues/14)
* [Add database support ](../issues/19)

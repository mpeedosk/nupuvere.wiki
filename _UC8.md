##Use case 8: Creating a new admin account
### Primary actor: 
Super admin
### Preconditions:
1. User has logged in to the web page and user has opened up Admin Page
2. System has displayed administrative page

### Postconditions:
1. User has successfully created a new admin account
2. System has saved new admin account information to the database

### Main success scenario:
1. User chooses administrators view from the menu [mockup]
(https://nupuvere.mybalsamiq.com/projects/nupuvere/Esileht%20-%20administraator)
2. System displays the administrators view
3. User enters the following information to the corresponding insertion fields:
  * Username
  * Email address
  * Password
  * Retyped password
4. User creates the new account
5. System saves the account data to the database
6. System displays the new account information in the administrators view table

### Functional requirements covered:
* 7. Only one admin (super admin) has to be able to create new admin accounts and delete them
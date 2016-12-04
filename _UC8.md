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
(https://nupuvere.mybalsamiq.com/mockups/4996772.png?key=3cfab793e75e6e3b7b3770b7157eeceabdde5109)
2. System displays the administrators view
[mockup]
(https://nupuvere.mybalsamiq.com/mockups/4997512.png?key=2ecd5ca2657398da611d0502eaa242c8dbd8ce00)
3. User chooses to create a new admin or moderator account
4. User enters the following information to the corresponding insertion fields:
  * Username
  * Full name
  * Email address
  * Password
  * Retyped password
  * Role
[mockup]
(https://nupuvere.mybalsamiq.com/mockups/4997783.png?key=1e6215d45d7a94246a9724f53e9f1bbab70f5c1d)
4. User creates the new account
[mockup]
(https://nupuvere.mybalsamiq.com/mockups/4997783.png?key=1e6215d45d7a94246a9724f53e9f1bbab70f5c1d)
5. System saves the account data to the database
6. System displays the new account information in the administrators view table
[mockup]
(https://nupuvere.mybalsamiq.com/mockups/4997783.png?key=1e6215d45d7a94246a9724f53e9f1bbab70f5c1d)

### Functional requirements covered:
* 7. Only super admins have to be able to create new admin or super admin accounts, modify and delete them
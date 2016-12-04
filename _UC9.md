## Use case 9: Creating a new user account
### Primary actor: Unregistered user 
### Preconditions: 
1. User has opened the webpage

### Postconditions:
1. System saves a new user account
2. User is logged in automatically and redirected to the homepage 

### Main success scenario:
1. User clicks on the create an account button [mockup]
(https://nupuvere.mybalsamiq.com/mockups/4996512.png?key=570773c4a253bc2850a07c1018c96558f84ee9cb)
2. System displays the registration form to the user
[mockup]
(https://nupuvere.mybalsamiq.com/mockups/4997442.png?key=f3d29ca8d88a1a2c5f712a48a407601aa12a3f74)
3. User fills in the blanks with the following information:<br>
a) Username <br>
b) First name<br>
c) Last name<br>
d) Email address<br>
e) Password<br>
f) Retyped password<br>
[mockup]
(https://nupuvere.mybalsamiq.com/mockups/4997442.png?key=f3d29ca8d88a1a2c5f712a48a407601aa12a3f74)
4. System validates user’s data
5. User clicks on the sign me up button [mockup]
(https://nupuvere.mybalsamiq.com/mockups/4997442.png?key=f3d29ca8d88a1a2c5f712a48a407601aa12a3f74)
6. System saves user’s data and notifies about the successful action
7. User is logged in and redirected to home page [mockup]
(https://nupuvere.mybalsamiq.com/mockups/4996511.png?key=18b122570130c5127f14151459cdcf92ff2e02c9)


### Exceptions:
**4.a User has chosen a username that already exists**<br>
4.a.1 System notifies user to pick another name<br>
4.a.2 User enters a new username<br>
4.a.3 Steps 4.a.1-4.a.2 will be repeated unless user chooses a new name that is unique<br>
4.a.4 Main success scenario continues from the step 5

**4.b User has chosen an email that already exists**<br>
4.b.1 System notifies user to insert a different email<br>
4.b.2 User enters a new email<br>
4.b.3 Steps 4.b.1-4.b.2 will be repeated unless user chooses an email that has not been registered before<br>
4.b.4 Main success scenario continues from the step 5

**4.c User's passwords don't match**<br>
4.c.1 System notifies user that passwords don't match<br>
4.c.2 User reinserts his passwords to the correspondent fields<br>
4.c.3 Steps 4.c.1-4.c.2 will be repeated unless user passwords match<br>
4.c.4 Main success scenario continues from the step 5

**4.d User has left one or several fields empty**<br>
4.d.1 System notifies user to fill in all the blanks<br>
4.d.2 User fills in the missing information<br>
4.d.3 Main success scenario continues from the step 5

### Functional requirements covered:
* 11.The system has to allow user registration with a following information:<br>
i.E-mail<br>
ii.Full name<br>
iii.Username<br>
iiii. Password

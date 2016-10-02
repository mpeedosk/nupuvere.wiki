## Use case 9: Creating a new user account
### Primary actor: Unregistered user 
### Preconditions: 
1. User has opened the webpage

### Postconditions:
1. System saves a new user account
2. User is logged in automatically and redirected to the homepage 

### Main success scenario:
1. User clicks on the create an account button
2. System displays the registration form to the user
3. User fills in the blanks with the following information:
a) Username 
b) First name
c) Last name
d) Email address
e) Password
f) Retyped password
4. User clicks on the sign me up button
5. System validates user’s data
6. System saves user’s data
7. User is logged in and redirected to home page

### Exceptions:
**3.a User has chosen a username that already exists**
3.a.1 System notifies user to pick another name
3.a.2 User enters a new username
3.a.3 Steps 3.a.1-3.a.2 will be repeated unless user chooses a new name that is unique

**3.d User has chosen an email that already exists**
3.d.1 System notifies user to insert a different email
3.d.2 User enters a new email
3.d.3 Steps 3.d.1-3.d.2 will be repeated unless user chooses an email that has not been registered before

**3.e User's passwords don't match**
3.e.1 System notifies user that passwords don't match
3.e.2 User reinserts his passwords to the correspondent fields
3.e.3 Steps 3.e.1-3.e.2 will be repeated if user passwords do not still match

**3.1 User has left one or several fields empty**
3.1.1 System notifies user to fill in all the blanks
3.1.2 User fills in the missing information
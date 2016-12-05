## Version 0.4 - 4th iteration
**New features:**
* New functionalities:
  - [Use case 2:](https://github.com/mpeedosk/nupuvere/wiki/_UC2) Registered user sees which exercises he has solved
  - [Use case 6:](https://github.com/mpeedosk/nupuvere/wiki/_UC6) Logging in to the webpage
  - [Use case 7:](https://github.com/mpeedosk/nupuvere/wiki/_UC7) Hiding an existing exercise
  - [Use case 8:](https://github.com/mpeedosk/nupuvere/wiki/_UC8) Creating a new admin account
  - [Use case 9:](https://github.com/mpeedosk/nupuvere/wiki/_UC9) Creating a new user account
  - [Use case 10:](https://github.com/mpeedosk/nupuvere/wiki/_UC10) Resetting the annual leader board
  - [Use case 11:](https://github.com/mpeedosk/nupuvere/wiki/_UC11) Beholding the leader board view
  - [Use case 14:](https://github.com/mpeedosk/nupuvere/wiki/_UC14) Searching for the specific exercise using search 
  - [Use case 15:](https://github.com/mpeedosk/nupuvere/wiki/_UC15) Password renewal
  - [Use case 17:](https://github.com/mpeedosk/nupuvere/wiki/_UC17) Making a hidden exercise visible
  - [Use case 18:](https://github.com/mpeedosk/nupuvere/wiki/_UC18) Deleting an existing admin account 
  - [Use case 19:](https://github.com/mpeedosk/nupuvere/wiki/_UC19) Beholding the leader board view (as user)
  - [Use case 22:](https://github.com/mpeedosk/nupuvere/wiki/_UC22) Changing admin account information
* Appropriate pop-up messages in Estonian
* Admin can from now on change main page logo picture
* Admin can from now on change contact information on main page
*Admin can from now on add four types of exercises: textual or numeric, multiple choice one correctm multiple choice many correct and ordering exercises
* Admin can from now on manipulate with main page menu categories:
  * Add new category
  * Choose the color of category
  * Change color of category
  * Change the order of categories
  * Delete category
* Admin can from now on import and export excersises from database as .xls file
* Admin can from now on reset annual leaderboard
* Admin can delete users
* All known bugs have been fixed


## Version 0.3 - 3rd iteration

**New features:**
* Core functionality:
  - [Use case 1:](https://github.com/mpeedosk/nupuvere/wiki/_UC1) User chooses an exercise to be solved
  - [Use case 3:](https://github.com/mpeedosk/nupuvere/wiki/_UC3) Adding a new exercise (admin) (currently only textual/numeric and multiple choice with one correct)
  - [Use case 4:](https://github.com/mpeedosk/nupuvere/wiki/_UC4) Updating an existing exercise (admin)
  - [Use case 5:](https://github.com/mpeedosk/nupuvere/wiki/_UC5) Deleting an existing exercise (admin)
  - [Use case 12:](https://github.com/mpeedosk/nupuvere/wiki/_UC12) Solving a chosen exercise
  - [Use case 13:](https://github.com/mpeedosk/nupuvere/wiki/_UC13) Skipping a chosen exercise
  - [Use case 16:](https://github.com/mpeedosk/nupuvere/wiki/_UC16) Adding new categories (admin)
  - [Use case 20:](https://github.com/mpeedosk/nupuvere/wiki/_UC20) Changing categories' order (admin)
  - [Use case 21:](https://github.com/mpeedosk/nupuvere/wiki/_UC21) Beholding the exercises information view (admin)
* New menu and logo design
* System notifies user after activities
* Admin can from now on choose what pictures are displayed on the homepage

**Known bugs:**  
* Logo and contact information are not aligned [Issue #86](https://github.com/mpeedosk/nupuvere/issues/86)
* Leaderboard button (hover) color is wrong in the menu [Issue #84](https://github.com/mpeedosk/nupuvere/issues/84)
* No notification is displayed when updating an exercise [Issue #83](https://github.com/mpeedosk/nupuvere/issues/83)
* Notification about receiving a point is not displayed when solving a multiple choice question [Issue #82](https://github.com/mpeedosk/nupuvere/issues/82)
* Answer is not saved when inserting textual/numeric exercise [Issue #81](https://github.com/mpeedosk/nupuvere/issues/81)
* Answer is not saved when inserting textual/numeric exercise [Issues #80](https://github.com/mpeedosk/nupuvere/issues/80)
* Mobile view is not ready
* Heroku problems (since heroku's filesystem is read-only, uploading images works a bit weird)

##Version 0.2 - 2nd iteration

**New features:**

* Database support
* Core functionality - User can view exercise text. Use case
* 4 default exercises
  - Matemaatika - Avastaja - Lihtne - Ülesanne 1
  - Matemaatika - Avastaja - Lihtne - Ülesanne 4
  - Matemaatika - Avastaja - Keskmine- Ülesanne 2
  - Matemaatika - Avastaja - Raske- Ülesanne 3
* User can log in with username user and password parool Use case
* User can view the hint
* User can move back to the exercise list

**Known bugs:** 
* Mobile view is missing a link to homepage issue #46
* "Tühista" and "Näita vastust" buttons not in the correct place on small screens issue #47
* Username and points not displaying correctly on small screens issue #48
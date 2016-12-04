_NB! Super admins can do the same functionalities like admins unless specifically told otherwise!_
*Bonus requirement, implemented if enough time

1. Admin has to be able to enter new exercises to the system [(UC3)](https://github.com/mpeedosk/nupuvere/wiki/_UC3)
  1. Allowed exercise types:
    - Textual exercises or numeric exercises
    - Textual and pictorial exercises
    - Multiple choice exercises (one or many correct)
    - Ordering exercises
  2. Admin has to add a correct answer to the exercise
  3. Adding the answer can be made in a following way:
    - Textual answers
    - Multiple choice answers (one or many correct)
    - Numerical answers
    - Ordering answers
  4. Exercises have to have (mandatory):
    - a title
    - content
    - correct answer(s)
    - an associated category added to it
    - a difficulty level added to it
    - related keywords*
  5. Admin has to be able to add multiple pictures to one exercise
  6. Admin has to be able to add subtitles to the added pictures in one exercise for referencing purposes
  7. Admin can add additional information such as:
    - hints (additional resources)
    - solution
    - author
  8. Admin has to be able to add a Creative Commons licence (CC) added to the corresponding exercise if necessary.
2. Admin has to be able to update existing exercises [(UC4)](https://github.com/mpeedosk/nupuvere/wiki/_UC4)
  1. Following items can be updated in the exercise:
    - Content
    - Title
    - Creator
    - Category
    - Age group
    - Solution
    - Answer
    - Difficulty level
    - Additional resources
    - Related keywords*
    - Pictures and their subtitles
3. Admin has to be able to hide existing exercises [(UC7)](https://github.com/mpeedosk/nupuvere/wiki/_UC7)
  1. Admin should be able to edit hidden exercises
  2. Admin should be able to make exercises visible [(UC17)](https://github.com/mpeedosk/nupuvere/wiki/_UC17)
4. Admin has to be able to delete an existing exercise [(UC5)](https://github.com/mpeedosk/nupuvere/wiki/_UC5)
5. Admin has to be able to see different exercises in the system and their content [(UC21)](https://github.com/mpeedosk/nupuvere/wiki/_UC21)
6. Admin has to be able to log in to the system with his information [(UC6)](https://github.com/mpeedosk/nupuvere/wiki/_UC6)
7. Only super admins have to be able to create new admin or super admin accounts, modify and delete them ([UC8](https://github.com/mpeedosk/nupuvere/wiki/_UC8), [UC18](https://github.com/mpeedosk/nupuvere/wiki/_UC18), [UC22](https://github.com/mpeedosk/nupuvere/wiki/_UC22))
8. Admin has to have an access to the leaderboard's following information: [(UC11)](https://github.com/mpeedosk/nupuvere/wiki/_UC11)
  1. User email
  2. User full name
  3. User score
  4. Position in the leaderboard
  5. Username
9. Admin has to have the ability to reset the annual leaderboard whenever it is needed [(UC10)](https://github.com/mpeedosk/nupuvere/wiki/_UC10)
10. Users have to be able to see annual and all-time leaderboard and their position in the leaderboard [(UC19)](https://github.com/mpeedosk/nupuvere/wiki/_UC19)
11. System has to allow user registration with a following user information: [(UC9)](https://github.com/mpeedosk/nupuvere/wiki/_UC9)
  1. Username
  2. Full name
  3. e-mail address
  4. Password
12. System has to allow registered user to log in with a username and password [(UC6)](https://github.com/mpeedosk/nupuvere/wiki/_UC6)
13. Registered and unregistered users have to be able to see exercises content and additional resources(hints) attached to them [(UC1)](https://github.com/mpeedosk/nupuvere/wiki/_UC1)
  - Exercise answers must be in random order
14. Unregistered user should be unable to enter and see the answer of the exercise
15. Registered user has to be able to solve the exercises [(UC12)](https://github.com/mpeedosk/nupuvere/wiki/_UC12)
  1. System has to give 1 point if the question is answered correctly on the first time user solves the exercise
  2. User can look at the hint of the exercise without losing the point
  2. System has to display the right answer to the user after he has solved the exercise correctly
  3. In a case when the answer was incorrect or left empty, system has to display the following notification to the user:
    - Try Again
  4. In a case when user has solved the exercise incorrectly he will have an option to look at the correct answer
    - If user chooses to look at the correct answer he will be unable to receive a point for that exercise from then on
  5. The system should ignore spaces and be case insensitive when comparing the answers
16. Registered user should see which exercises he has already solved ([UC2](https://github.com/mpeedosk/nupuvere/wiki/_UC2))
17. User (and unregistered user) have to be able to choose exercises from different categories ([UC1](https://github.com/mpeedosk/nupuvere/wiki/_UC1), [UC2](https://github.com/mpeedosk/nupuvere/wiki/_UC2))
  1. Categories can be following:
    - Mathematics
    - Chemistry
    - Physics 
    - Biology
    - Geography
    - Additional categories can be added
  2. Each category has to have exercises in different age groups: 
    - Kindergarten - 2nd grade
    - 3rd - 6th grade
    - 7th - 9th grade
    - 10th - 12th grade
  3. Each age group has to have different difficulty levels: 
    - Easy
    - Medium
    - Hard
18. User should be able to skip the current exercise and move on to the next one in the same difficulty level  [(UC13)](https://github.com/mpeedosk/nupuvere/wiki/_UC13)
  - Skipping to the previous or next exercise can be done only through menu
19. The system must allow registered and unregistered users to search for exercises using keywords* [(UC14)](https://github.com/mpeedosk/nupuvere/wiki/_UC14)
20. Admin has to be able to see following statistics: 
  1. How many times each exercise has been solved correctly
  2. How many times each exercise has been solved incorrectly
  3. How many attempts have made to solve the exercise
21. Admin has to be able to export exercise content in XLS format
  - Admin can import existing exercises in the XLS format *
22. System must allow users and admins to renew their passwords if they are unable to log in [(UC15)](https://github.com/mpeedosk/nupuvere/wiki/_UC15)
23. Admin has to be able to add new exercise categories to the system and choose their order ([UC16](https://github.com/mpeedosk/nupuvere/wiki/_UC16), [UC20](https://github.com/mpeedosk/nupuvere/wiki/_UC20))<br>
24. Admin has to be able to choose homepage pictures
25. The system has to give feedback when (Questionnaire about usability and satisfaction which is filled by sample users and sample administrators):
  - Any button is clicked (Shows visual animation so user understands that button is clicked and user has control)
  - Mouse is hovered over webpage logo (Logo animation)
  - Mouse is hovered over menu categories (Menu animation)
  - Help button (?) is clicked (System should provide helpful information)
  - Admin clicks "Apply changes" button
  - Admin hovers over admin page list elements
  - Admin hovers over admin page menu categories
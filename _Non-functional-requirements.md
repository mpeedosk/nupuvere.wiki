# Performance
1. The system must support the following resolutions: from 320x480 to 1920x1080
  - Testing will be performed on developer tools like Chrome browser extension "Resolution test"
2. The system must be capable of handling at least 5000 users (not concurrent)
  - Load testing will be performed with apache JMeter tool
3. The system must support the latest version of the most common browsers, e.g. Chrome, Internet Explorer and Firefox
  - System will be tested with newest versions of common browsers: Chrome, Internet Explorer and Firefox
4. The system should have basic keyboard support, i.e. submitting question answers with enter key, switching between different text boxes with tab key
  - Manual testing of the system and checking if enter and tab keys work like they should
5. The system must be also fitted for using on smartphone or tablet
  - System will be tested on smartphone, tablet and personal computer
6. Each exercise should have buttons for: submitting, additional resources, showing the solution, moving to the next exercise, moving back to the exercise list view
  - Checking system manually if it displays buttons for mentioned actions
  - The additional resources button should be invisible, if the exercise does not have this field entered.
7. The system allows files up to 5MB to be uploaded

# Usability
1. 95% of users will be able to use the system without requiring assistance
  - We will monitor 10 users from different age groups and record their actions
2. The system must be usable by young children (aged 6-7)
  - We will monitor 10 users from children age group and record their actions
3. All exercises should be accessible with no more than 3 clicks
  - System will be tested manually and actions will be recorded
4. The system should encouragingly inform the user when a wrong answer is submitted
  - At the end of monitoring sampel users they fill questionnaire about usability and satisfaction
5. The system should give feedback when (Questionnaire about usability and satisfaction which is filled by sample users and sample administrators):
  - Hint button is clicked (displays hints)
  - Answer button is clicked (Should warn before showing answer that exercise will not give points if answer is checked)
  - Answer is checked (Should say that points are not given for this exercise) 
  - Any button is clicked (Shows visual animation so user understands that button is clicked and user has control)
  - Mouse is hovered over webpage logo (Logo animation)
  - Mouse is hovered over menu categories (Menu animation)
  - Help button (?) is clicked (System should provide helpful information)
  - Admin clicks "Apply changes" button
  - Admin hovers over admin page list elements
  - Admin hovers over admin page menu categories
6. When user views the answer for an exercise, it should display "You cannot receive points..." message only if the user has not solved the exercise before and the user has not  already seen the answer.
7. If the exercise does not have a solution, the solution box should not be displayed.
8. In the exercise view, the side menu should display 4 previous, the current exercisse and 4 next exercises (if exists)
9. The exercise side menu should not be displayed on mobile and tablet

# Availability
1. System may be unavailable at most 2 hours per week
 - This can be checked by analysing system up-time from the server logs

# Safety
1. System must maintain the connection between exercise and category when category is accidentally removed and then added again
 - User who has administrator rights will delete category and then adds it again. Result will be recorded
2. System must not crash when invalid input is inserted
 - There will be automated tests to see how system behaves
3. System must not allow uploading wrong file format e.g. administrator uploading .exe file as image file
  - Manual testing with different file formats
4. Administrator cannot delete himself/herself in the administrators view.

# Reliability
1. Default field length limit is 255 characters.
2. Exercise title can be at most 37 characters. In the age group view if the title exceeds 25 characters the ending will be replace with "...". For the exercise view the side menu title length limit is 11 characters.
3. Category name can be at most 14 characters to ensure it will fit in the allocated space.
4. Username lenght limit is 20 characters.
5. Password must be at least 6 characters in length
4. The system should give feedback when :
  - User tries to upload a file over 5MB
  - User tries to upload a file in the wrong format
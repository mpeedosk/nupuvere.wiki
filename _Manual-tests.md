## Manual testing
### All the functional requirements have been tested and work with the current build.

1. FR 1.i. & 1.iii. Admin can add following exercises to the system.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1i.PNG)<br/>
One of each exercise has been added.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1i2.PNG)<br/>
2. FR 1.ii. Admin will get an error, if he/she tries to enter an exercise with no correct answer.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1ii.PNG)<br/>
3. FR 1.iv., 1.vii. & 1.viii Mandatory fields have been marked with "*" <br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1iii.PNG)<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1iii2.PNG)<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1iii3.PNG)<br/>
4. FR 1.v. & FR 1.vi. Multiple pictures can be added to an exercise<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1vi.PNG)<br/>
Same exercise in the actual page<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/1vii.PNG)<br/>
5. FR 2.i. Everything is the same as in 2., but instead of a create button, we have an update button. <br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/2i.PNG)<br/>
After changing some fields, we can see that update works<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/2ii.PNG)<br/>
6. FR 3., 3.i. & 3.ii. Admin can successfully hide and show exercises, both can be edited normally. <br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/3.PNG)<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/3i.PNG)<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/3ii.PNG)<br/>
7. FR 4. Any exercises can be deleted. FR 20. We can see how many time exercises have been attempted, solved and what's their ratio <br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/4.PNG)<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/4i.PNG)<br/>
8. FR 5. All exercises are displayed in the table on the administrator exercises page.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/5.PNG)<br/>
9. FR 6. & FR 12. Admin and regular users can log in on the main page using their username/email and password. <br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/6i.PNG)<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/6.PNG)<br/>
Normal user is logged in
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/12.PNG)<br/>
10. FR 7. Regular admins cannot see or access the page to add new admins.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/7i.PNG)<br/>
Super admins can add, modify and remove existing admins.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/7.PNG)<br/>
Modifying admins <br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/7ii.PNG)<br/>
11. FR 8. All the required information is displayed in the table.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/8.PNG)<br/>
12. FR 9. There exists a button for resetting the points.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/9.PNG)<br/>
All the points have been successfully reset.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/9i.PNG)<br/>
13. FR 10. Any user can view the leaderboard<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/10.PNG)<br/>
14. FR 11. Registration form has all the required fields<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/11.PNG)<br/>
15. FR 13. & FR 14. All users can see exercise content and hints (if exists)<br/>
Exercise view for unregistered user. The answer button is grayed out and cannot be clicked.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/13i.PNG)<br/>
Exercise view for registered user. It is also clear, that answers are randomized<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15.PNG)<br/>
16. FR 14. i.-vi. Registered users can solve exercises<br/>
Registered user screen before submitting the answer<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15.PNG)<br/>
i. After answering, we can see that the points have increased by 1<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15i.PNG)<br/>
ii. We can look at the hint, points don't change.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15ii.PNG)<br/>
iii. The solution is also visible after answering.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15iii.PNG)<br/>
iv. When entering an incorrect answer, a message is shown.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15iv.PNG)<br/>
v. The user can click the button to display the correct answer.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15v.PNG)<br/>
v. A message is displayed indicating that points cannot be gotten from this exercise anymore.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15v2.PNG)<br/>
vi. System is case insensitive and ignores spaces.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/15vi.PNG)<br/>
17. FR 16. Solved exercises are displayed in green.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/16.PNG)<br/>
18. FR 17. All the categories, age groups and difficulties are working.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/17.PNG)<br/>
19. FR 18. Exercise view before pushing the "next" button.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/18.PNG)<br/>
Exercise view after pushing the next button, on the side menu we can see that we are on the next exercise.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/18i.PNG)<br/>
20. FR 19. All users can use the search functionallity<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/19.PNG)<br/>
21. FR 21. Export is functional and and after clicking the button, we are told to please wait. The download will automatically begin once the system is finished processing<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/21.PNG)<br/>
We can see that the browser has finished downloading.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/21i.PNG)<br/>
Import works the same way, but instead of downloading something, you upload the file to the system.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/21ii.PNG)<br/>
22. FR 22. Password can be reset by pressing "Forgot password" link on the front page.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/22.PNG)<br/>
After entering your e-mail, the system will send you a mail.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/22i.PNG)<br/>
After clicking the link in the mail, the system redirects to a page, where you can enter a new password.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/22ii.PNG)<br/>
After entering new credentials, it is possible to log in with them.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/22iii.PNG)<br/>
23. FR 23. Adding new categories is working.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/23.PNG)<br/>
After clicking the "Add new" button, the page is refreshed and a success message is displayed.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/23i.PNG)<br/>
We can see that the new category is in the last position.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/23ii.PNG)<br/>
Changing the order of categories works as well (Matemaatika ja Keemia)<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/23iv.PNG)<br/>
On the main page we can see as well that they have changed.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/23v.PNG)<br/>
24. FR 24. Administrator can choose which image to change by clicking on the current image.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/24.PNG)<br/>
After choosing an image and clicking the "Update" button, we can see that the second image has changed.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/24i.PNG)<br/>
The image has changed on the main page as well.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/24ii.PNG)<br/>
25. FR 25. The system gives feedback.<br/>
Button before it has been clicked <br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/25.PNG)<br/>
Button after it has been clicked and indicating that it's loading.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/25i.PNG)<br/>
Menu works by hovering.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/25ii.PNG)<br/>
Help buttons indicating that they can be clicked for more information.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/25iv.PNG)<br/>
Popup after help button has been clicked.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/25iv.PNG)<br/>
Hover message is correctly displayed.<br/>
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/manual/25vi.PNG)<br/>
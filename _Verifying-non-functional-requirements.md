##Requirements we verified
###Performance
Some of the performance testing was done under a load of 50 active virtual users.
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/load.png)
**The system supports the latest version of the most common browsers Chrome and Firefox**

  - To ensure browser compatibility of the website we developed front-end with different vendors in mind: that means fallbacks for javascript and css. To make sure everything works as intended we tested the core use cases in both browsers, after that we proceeded with testing rest of the use cases. Since no problems occurred we can confirm that the website supports Mozilla Firefox and Google Chrome. We also tested Internet Explorer and Microsoft Edge and found that the functionality works but there are some minor cosmetic differences(e.g. svg loader icon does not spin).
  - The functionality was tested on Google Chrome version 49.0.2623.75 (64-bit), Mozilla Firefox version 50.0 (64-bit), Microsoft Edge 39.14931.1000.0, Internet Explorer version 11.1000.14931.0

Front Page on Google Chrome
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/chrome.PNG)
Front Page on Mozilla Firefox
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/firefox.PNG)
Front Page on Microsoft Edge
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/edge.PNG)
Front Page on Internet Explorer 11
![](https://raw.githubusercontent.com/mpeedosk/nupuvere/master/testing/ie.PNG)


**The system has basic keyboard support, i.e. submitting question answers with enter key, switching between different text boxes with tab key**
  - Every input field was tested using both tab end enter. In all cases the output was as intended, when the field is the last field in the form, pressing enter will submit it, otherwise enter will go to the next field. Tab key will always go to the next field or back to start.

**The system must support the following resolutions: from 320x480 to 1920x1080**
  - This requirement was tested with Chrome developer tools using the responsive screen option. The screen width was increased from 320px to 1920px and height from 480px to 1080px with 1px at a time. We did not encounter problems width different screen sizes.

###Usability
**All exercises are accessible with no more than 3 clicks on desktop and 6 clicks on mobile**
  - If the main menu is on the screen (desktop) then every exercise is always at most 2 clicks away.
  - If the user is on administrator pages, registration page or 404 page it takes one click to get back to the page with menu, so total clicks would be 3.
  - If the user is on the mobile, then every exercise is at most 5 clicks away through the menu, so so maximum number of clicks can be 6.

**When user views the answer for an exercise, it displays "You cannot receive points..." message only if the user has not solved the exercise before and the user has not  already seen the answer.**
  - After answering the question, the system does not show the message. Clicking the "Show answer" button after you've already clicked it once does not bring up the message. The message is only shown once per exercise. 

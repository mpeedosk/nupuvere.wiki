##Requirements we verified
###Performance
3. The system supports the latest version of the most common browsers Chrome and Firefox

  - To ensure browser compatibility of the website we developed front-end with different vendors in mind: that means fallbacks for javascript and css. To make sure everything works as intended we tested the core use cases in both browsers, after that we proceeded with testing rest of the use cases. Since no problems occurred we can confirm that the website supports Mozilla Firefox and Google Chrome. We also tested Internet Explorer and Microsoft Edge and found that the functionality works but there are some minor cosmetic changes (e.g. svg loader icon does not spin).
  - The functionality was tested on Google Chrome version 49.0.2623.75 (64-bit), Mozilla Firefox version 50.0 (64-bit), Microsoft Edge 39.14931.1000.0, Internet Explorer version 11.1000.14931.0

4. The system has basic keyboard support, i.e. submitting question answers with enter key, switching between different text boxes with tab key
  - Manually tested the system

###Usability
3. All exercises are accessible with no more than 3 clicks
  - System was tested manually
    - Exercises are accessible with 2 clicks from pages with menu
    - From registration page and admin page it takes 1 click to access page with menu
5. When user views the answer for an exercise, it displays "You cannot receive points..." message only if the user has not solved the exercise before and the user has not  already seen the answer.
  - System was tested manually

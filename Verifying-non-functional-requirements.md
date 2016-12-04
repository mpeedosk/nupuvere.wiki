Verifying non-functional requirements'. You demonstrate how you performed verification on at least two different non-functional requirements. On most applications I recommend to select the requirements from the performance and usability categories. If you decide to verify different aspects, I recommend to consult with me first.

    Teams who verify performance requirements should stress test the application under load similar to it's real-life conditions. For example on web applications you should generate test data in database simulating real life situation and simulate the number of end users concurrently using the application. Simulating end users can done for example with the help of JMeter.
    Teams who verify usability requirements should monitor end users - each team should monitor at least five end users using their application without external support. Team should record the end users actions and verify whether it satisfied the usability requirements. 

##Requirements we verified
###Performance
3. The system supports the latest version of the most common browsers Chrome and Firefox
  - System was tested with newest versions of common browsers: 
Google Chrome version 49.0.2623.75 (64-bit) and above, Mozilla Firefox version 50.0 and above
4. The system has basic keyboard support, i.e. submitting question answers with enter key, switching between different text boxes with tab key
  - Manually tested the system

###Usability
3. All exercises are accessible with no more than 3 clicks
  - System was tested manually
5. When user views the answer for an exercise, it displays "You cannot receive points..." message only if the user has not solved the exercise before and the user has not  already seen the answer.
  - System was tested manually

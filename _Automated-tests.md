Automated tests are located in the /tests directory.

Currently there are 2 test files: [ExerciseTest.php](https://github.com/mpeedosk/nupuvere/blob/master/tests/ExerciseTest.php) and [UITest.php](https://github.com/mpeedosk/nupuvere/blob/master/tests/UITest.php). ExerciseTest provides tests for backend testing while UITest focuses on the user interaction of the site.

# Iteration 4
The automated tests cover all the core use cases (as described in [iteration 3 release notes](https://github.com/mpeedosk/nupuvere/wiki/Release-notes#version-03---3rd-iteration))

In addition, the tests cover the following use cases.
 - [Use case 7:](https://github.com/mpeedosk/nupuvere/wiki/_UC7) Hiding an existing exercise
 - [Use case 14:](https://github.com/mpeedosk/nupuvere/wiki/_UC14) Searching for the specific exercise using search
 - [Use case 17:](https://github.com/mpeedosk/nupuvere/wiki/_UC17) Making a hidden exercise visible

Overall there are 50 tests with 349 assertions.

# Iteration 3
The covered use cases are:
  - [Use case 3:](https://github.com/mpeedosk/nupuvere/wiki/_UC3) Adding a new exercise (admin)
  - [Use case 12:](https://github.com/mpeedosk/nupuvere/wiki/_UC12) Solving a chosen exercise

Overall there are 23 tests with 164 assertions.

The tests can be ran on demand by entering the command `phpunit` on the command line, while in the project root directory.

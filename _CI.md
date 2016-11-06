# Continuous Integration

We are using CircleCI as our service. CI has been running since 28.09.2016

[CI in commits](https://github.com/mpeedosk/nupuvere/commits/master)

Circle ci monitors the VCS, checks out the new code, builds it together, runs the automated tests and deploys the application to the heroku server (if all tests pass).

In case of errors, the system sends us emails and displays a red cross in the commits. 
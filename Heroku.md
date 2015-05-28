# Setting up the Fiazard app on Heroku

We basically followed this [walkthrough](https://devcenter.heroku.com/articles/getting-started-with-java).
However, we had to deal with some differences between the walkthrough and our Fiazard app.
These differences, and how we dealt with them, are explained here.

## Gradle
The walkthrough is based on a maven project, while we have a gradle project.
Out of the box, Heroku provides a [buildpack](https://devcenter.heroku.com/articles/buildpacks) for [gradle](https://github.com/heroku/heroku-buildpack-gradle), so no problem there.



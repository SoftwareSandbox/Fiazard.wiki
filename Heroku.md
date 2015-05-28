# Setting up the Fiazard app on Heroku

We basically followed this [walkthrough](https://devcenter.heroku.com/articles/getting-started-with-java).
However, we had to deal with some differences between the walkthrough and our Fiazard app.
These differences, and how we dealt with them, are explained here.

## Gradle
The walkthrough is based on a maven project, while we have a gradle project.
Out of the box, Heroku provides a [buildpack](https://devcenter.heroku.com/articles/buildpacks) for [gradle](https://github.com/heroku/heroku-buildpack-gradle). By default, the gradle buildpack looks for a "stage" task in your gradle file. In our first attempt, we provided a task that just depends on the build task, like so:

`task stage {
  dependsOn build
}`

The problem was that the integration tests were failing. The MongoDBRule that we use in our tests, is hardcoded to use a local MongoDB. Heroku doesn't provide a Mongo service like out Travis CI does. So, we changed our stage task so that it only assembles the app, without testing it.

![](https://docs.gradle.org/current/userguide/img/javaPluginTasks.png)

`task stage {
  dependsOn assemble
}`



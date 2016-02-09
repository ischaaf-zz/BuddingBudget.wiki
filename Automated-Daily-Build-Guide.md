For automated daily testing we are using Jenkins for scheduling and email notifications as well as Grunt to actually run the build. We installed Jenkins on a dedicated server and, using the Git plugin, attached it to our project on Github. The project was then scheduled to be build once every 24 hours at 9:00am, with an email being sent out to our google group after every build (success or failure).

Finally for the actual build we included a Gruntfile that
* lints all files
* runs unit tests
* builds the app for the android platform.

We highly recommend that if you want to set up your own automated daily builds, you use [this Gruntfile](https://github.com/ischaaf/BuddingBudget/blob/master/client/Gruntfile.js), as it is highly useful, and if we were to add your contribution to the app, those are some of the tests we would run it through.
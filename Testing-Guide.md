After downloading the source code, there are two ways of running the test suite for the application:

##Run via grunt
* Install prerequisites for test runner by running "npm install" and "npm install -g grunt-cli" in the root directory for the app. You may need to put sudo before the command on Linux, or run the command prompt as an administrator on Windows.
* Call either "grunt jasmine" to just run the Jasmine unit test suite, or just "grunt" to lint all application files, run the test suite, and build the app.

##Run via HTML test runner -
* Open www/SpecRunner.html in the browser of your choice.
* Refresh page to re-run tests, or click a specific test / suite of tests to re-run it

##Add new source / test files
* Add the file to www/js if it’s a new source file for the app, www/spec/tests if it’s a new test file, or www/spec/helpers if it’s a new helper file for the tests
* Add a reference to the new script in www/SpecRunner.html
* Note: files added to www/js/lib will not be considered in the linting phase

##Test Coverage
Running the tests using grunt will also generate test coverage statistics. The metric webpage can then be accessed at [repository_root]/client/bin/coverage/index.html. You can also access a periodically updated version of the test coverage data [here](http://www.buddingbudget.com/dev/test_coverage).

##Server Testing Note
This documentation is all aimed at testing the code for the phone application portion of the Budding Budget codebase. Documentation for testing the server-side code will be added once the testing strategy for the server-side code has been established.
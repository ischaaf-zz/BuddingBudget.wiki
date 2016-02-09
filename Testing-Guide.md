After downloading the source code, there are two ways of running the test suite for the application:

##Run via grunt
* Install prerequisites for test runner by running "npm install" in the root directory for the app
* Call either "grunt jasmine" to just run the Jasmine unit test suite, or just "grunt" to lint all application files, run the test suite, and build the app.

##Run via HTML test runner -
* Open www/SpecRunner.html in the browser of your choice.

##Add new source / test files
* Add the file to www/js if it’s a new source file for the app, www/spec/tests if it’s a new test file, or www/spec/helpers if it’s a new helper file for the tests
* Add a reference to the new script in www/SpecRunner.html
* Note: files added to www/js/lib will not be considered in the linting phase

This documentation is all aimed at testing the code for the phone application portion of the Budding Budget codebase. Documentation for testing the server-side code will be added once the testing strategy for the server-side code has been established.
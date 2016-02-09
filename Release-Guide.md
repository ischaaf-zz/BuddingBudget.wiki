As of now, moving a built release from our daily build system to our customer-facing website is a manual process. Once our automated system has been shown to work consistently, we will change this so a nightly build will be accessible by the customer.

For now, to release a new customer-facing version of the project, perform the following steps:

* Add new labels and milestones to the GitHub ZenHub Boards
* Retrieve a zip of the updated source code from the repository
* Retrieve the compiled binary from the Jenkins CI builder
* Upload to the download section of the buddingbudget.com website

Again, this is just a temporary process until we fully integrate the Jenkins CI server we're using for our builds and the customer-facing website.
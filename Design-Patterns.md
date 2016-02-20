Our StorageManager acts as a decorator for the DataManager class. We wanted DataManager to be a dumb cache, without much of an idea of what the data it's holding means, so it only has very basic and generic getter and setter functions. StorageManager has functions for adding / changing entries and updating specific fields, and calls the appropriate DataManager function.

------------------

INSERT SECOND HERE

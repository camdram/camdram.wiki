Camdram has a (growing but still somewhat incomplete) set of tests, which are used to verify that Camdram is working.

 To run them you require `php5-sqlite` (it uses an in-memory SQLite database) and PHPUnit. The version of PHPUnit in the repositories may be sufficient, but if you get errors you can install PHPUnit from PEAR instead (uninstall the repository version first):

    sudo apt-get install php-pear
    sudo pear config-set auto_discover 1
    sudo pear install pear.phpunit.de/PHPUnit

All the tests can then be run using:

    ./runtests

It is a good idea to run this before committing any significant changes, as it might detect if you've broken some functionality (caused a 'regression'). Of course, the effectiveness of the tests depends on their coverage - more can be done but the work so far has prioritised commonly used features (e.g. the login flow).

There are two broad types of tests currently included in the source code: unit tests (written using [PHPUnit](http://phpunit.de/manual/3.7/en/index.html)) and functional tests (written using [Behat](http://behat.org/)).

## PHPUnit tests
These can be run by themselves using

    phpunit -c app

These each test a small part of the source code (normally a single class), while 'mocking out' the classes it depends on in order to isolate bugs that might exist elsewhere and to ensure they run quickly (e.g. it shouldn't use the database or make calls to external web services).

These tests live in the 'Tests' folder of each bundle. The folder structure inside 'Tests' mirrors the folder structure of the bundle. The [unit test for TextService](https://github.com/camdram/camdram/blob/master/src/Acts/CamdramBundle/Tests/Service/TextServiceTest.php) is one of the simpler examples to get started with, and the [PHPUnit docs](http://phpunit.de/manual/3.7/en/writing-tests-for-phpunit.html) are excellent.
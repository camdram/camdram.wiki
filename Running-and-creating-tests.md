Camdram has a (growing but still somewhat incomplete) set of tests, which are used to verify that Camdram is working.

 To run them you require `php5-sqlite` (it uses an in-memory SQLite database) and PHPUnit. The version of PHPUnit in the repositories may be sufficient, but if you get errors you can install PHPUnit from PEAR instead (uninstall the repository version first):

    sudo apt-get install php-pear
    sudo pear config-set auto_discover 1
    sudo pear install pear.phpunit.de/PHPUnit

All of Camdram's tests can be run using:

    ./runtests

It is a good idea to run this before committing any significant changes, as it might detect if you've broken some functionality (caused a 'regression'). Of course, the effectiveness of the tests depends on their coverage - more can be done but the work so far has prioritised commonly used features (e.g. the login flow).

There are two broad types of tests currently included in the source code: unit tests (written using [PHPUnit](http://phpunit.de/manual/3.7/en/index.html)) and functional tests (written using [Behat](http://behat.org/)).

## PHPUnit tests
These can be run by themselves using

    phpunit -c app

These each test a small part of the source code (normally a single class), while 'mocking out' the classes it depends on in order to isolate bugs that might exist elsewhere and to ensure they run quickly (e.g. they shouldn't use the database or make calls to external web services).

These tests live in the 'Tests' folder of each bundle. The folder structure inside 'Tests' mirrors the folder structure of the bundle. The [unit test for TextService](https://github.com/camdram/camdram/blob/master/src/Acts/CamdramBundle/Tests/Service/TextServiceTest.php) is one of the simpler examples to get started with, and the [PHPUnit docs](http://phpunit.de/manual/3.7/en/writing-tests-for-phpunit.html) are excellent.

Unit tests can also be a form of documentation of the code (e.g. if you wondered what exactly the 'detectLinks' method does in TextService you could look at e.g. the 'testDetectLinks_Urls' method of its test).

## Behat tests
[Behat](http://behat.org/) is used for functional tests. These automatically drive the website as a user would and test for certain outcomes (e.g. there's a test that fills in the 'create account' form then checks that you are logged in). They can be run indivudally for each bundle using:

    php app/behat @ActsCamdramBundle
    php app/behat @ActsCamdramSecurityBundle

The tests are defined in '.feature' files in the 'Features' folder of each bundle. E.g. the aforementioned 'create account' feature file starts:
```cucumber
Feature: Signing up for a Camdram account
  In order perform non-readonly actions on Camdram
  I need to be able to create a user account

Scenario: I successfully sign up for an account
  Given I am on "/auth/create-account"
  And I fill in the following:
      | Name                                          | New User             |
      | acts_camdrambundle_usertype_email             | new.user@camdram.net |
      | acts_camdrambundle_usertype_password_password | testpassword         |
      | Confirm password                              | testpassword         |
      | acts_camdrambundle_usertype_occupation        | No                   |
      | acts_camdrambundle_usertype_graduation        | 2012                 |
  And I press "Register" without redirection
  Then I should receive an email at "new.user@camdram.net" with:
    """
    new.user@camdram.net
    """
  When I follow the redirection
  Then I should see "New User" in the "#account-link" element
```

These tests are written in pseudo-plain English, and each line is matched (using regexes) against a set of built-in rules as well as some custom rules, most of which are defined in 'Context' classes in src/CamdramBackendBundle/Features/Context. They run using a simulated web browser built into Symfony (no actual HTTP requests are made).

A fresh in-memory SQLite database is created for each scenario (this is reasonably fast because it is only stored in RAM). It is not populated with any data fixtures however - each test is responsible for creating the rows it requires.

Functional tests are useful as they allow whole features and UI flows to be completely tested, but they are much slower than unit tests so should be reserved for more important features. They are also more brittle because they depend on the entire stack of dependencies (e.g. if there's a problem with the database then all the tests will fail even though the problem lies elsewhere).

## Travis CI
`./runtests` is run automatically 'in the cloud' by Travis CI each time someone pushes new code to Github. The results and the status of any running tests can be viewed at https://travis-ci.org/camdram/camdram.

If one of your commits causes the tests to fail, Travis CI will send you an e-mail notifying you, which will contain a link to the output of the failed tests. If this happens, it is likely that your work has caused a regression somewhere - it should be possible to work out the problem by browsing the output of the tests. If it's not obvious then contact another Camdram dev or raise another issue on Github.

Travis uses the .travis.yml configuration file in the root of the repository.
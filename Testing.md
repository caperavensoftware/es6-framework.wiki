# Testing
There are a couple of scenarios you may be interested in for testing:

* Running a test and making sure everything works fine.
* Running code coverage on files that are tested
* Debug tests
* Audit source code to see what files have tests.

## Details
Testing frameworks being used are:

* [Karma](https://karma-runner.github.io/0.13/index.html)
* [Mocha](https://mochajs.org/)
* [Chai](http://chaijs.com/)
* [Sinon](http://sinonjs.org/)
* [Instabul](https://www.npmjs.com/package/istanbul)

## Karma / Debugging
The main reason for running karma is debugging your tests in the browser.
It is currently set up to run all tests but if you only want to run particular tests you can edit the karma.conf.js file.
There are two ways to run the karma tests:

* karma start
* npm test

Currently visual studio code does not allow for inline sourcemaps on their debugger.   
Once that changes you will also be able to debug your karma tests from in vs code.

## Unit Testing
To run all the tests and make sure that they pass use the **test-unit** command.   
This will run mocha on all the test in the "test/unit" folder.

You can run a single test file by providing the attribute "--filename" and the name of the file to run relative to the "test/unit/" folder.   
`gulp test-unit --filename calculatorTests.js`
This will run the test file "tests/unit/calculatorTests.js"

## Code coverage
If you want to see code coverage on all your tests use the **coverage-unit** command.   
This command will generate a coverage folder in the root. A html report is dumped in this folder.   
To see details open index.html file found in "/coverage/Icov-report/" in any browser.

There is one downside to code coverage as it is today.  
It only shows you coverage of files that have tests running on them.   

## Missing tests report
To get a idea of what code has tests you can use the **missing-tests** command.   
This will generate a json file under coverage called "missingTests.json"
This will show you what source files where checked, what classes in that source file was audited and if that class was included in any test file. If the "hasBeenImportedInTest" flag is true, that class has been used in a import statement in a test file. This is normally enough to get a idea if a class has been used in tests and if it has then the code coverage should take it from there. This is a easy way to see what files have been covered by some kind of test.
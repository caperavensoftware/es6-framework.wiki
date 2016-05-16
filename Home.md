# es6-framework

## Introduction
The purpose of this framework is to provide a baseline for developing es6 based code.

## Gulp

The gulp scripts provide for:

Testing  
Building  
Auditing code  
Publishing  
Cleaning the structure  

## Testing.
Testing is performed using Mocha, Chai and Karma.  
To run the tests you use the following command:  
`npm test` or   
`karma start`   
This will run the test.  

Running karma provides you with the ability to debug your tests.
If you only want to run a particular test, you need to edit karma.conf.js
Under "jspm" edit the loadFiles path to be only the files you want to have the tests run on.

## More
There are a lot of build commands that provide you with a variety of automated tasks.
See the wiki pages related to the subject you are interested in.

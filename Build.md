# Build automation
The build automation commands are responsible for transforming source code into production code.   
This is not limited to js files.

The current build commands are:

* build-js
* build-sass

Each build command first runs a cleanup of the related folders.  
Javascript files are compiled to the app folder.   
Sass files are compiled to the styles folder.
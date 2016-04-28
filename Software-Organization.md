Below is an outline of Oncoscapes folder structure and key files

## / (Base Directory)
Contains the following:
* Informational files such as the readme.md, contributors.md, and license information.
* Docker install file
* Install Scripts for MacOS and Linux

## /Server
The server directory contains all the files required to run the server portion of Oncoscape.  
* Start.JS - Node JS files used to start Oncoscape
* Configuration.JS - Contains default ports used by the Oncoscape server.  All configurations can be overridden using command line arguments
* Server-Proxy.JS - Node JS proxy server used to route requests to both the web server and socket server.
* Server-Http.JS - Oncoscape HTTP server based on Node Express
* Server-Socket.JS - Oncoscape Socket server based on SockJS
* R-process.JS - Node process that gets spawned for every connected client.  This allows socket communications to be passed to R for processing.

#### /Server/Public
The server public directory contains the production files that are generated as a result of running /client/gulp build.  For more information on these files and the production build process see the ‘Build Process’ section of this documentation.

## /Client
The client directory contains all of the development client side HTML, Javascript and SCSS.  Moreover it contains the Gulp server manifest and Bower dependencies. (See Instrumentation above).
* Bower.json - List of javascript libraries included in Oncoscape .
Learn More: http://bower.io/ 
* Packages.json - List of node modules necessary to run Gulp 
* Gulpfile.js - Bootstrap file for gulp.  For specific information on gulp instructions view files under /Client/Gulp . 
Learn More: http://gulpjs.com/
* Karma.conf.js - Karma Test Framework Configuration for Javascript Files.   Learn More: https://karma-runner.github.io/0.13/index.html 
* Protractor.conf.js - Protractor Test Framework Configuration For Angular.JS .  Learn More: https://angular.github.io/protractor/#/

#### /Client/Bower_Components
Contains all javascript, CSS and HTML resources managed by bower.  These files are injected into the HTML via gulp and used by the build process.    
Learn More: http://bower.io/

#### /Client/E2E
Contains end to end tests to be executed by Karma and Protractor. 
  Learn More: https://angular.github.io/protractor/#/

#### /Client/Gulp
Contains gulp build instructions that govern the production build process; automated testing framework, development environment and more. 
Learn More: http://gulpjs.com/

#### /Client/Node_Modules
Contains all NodeJS modules required by Gulp

#### /Client/Src
The client source directory is the most important directory to be aware of when developing new features for Oncoscape.  This is the location where all custom client side code and assets should be included.  Oncoscape is a single page application and the Index.HTML file for the site is located in this directory.

#### /Client/Src/Assets
This directory contains all image, video and other multimedia assets used in Oncoscape.

#### /Client/Src/App
This directory contains the main configuration files and global styles used in Oncoscape.  
* index.scss - Global styles and bootstrap SASS overrides.
 Learn More: http://sass-lang.com/guide 
* index.route.js - Contains all routing instructions for Oncoscape.  This facilitates deep linking and page changes.  Every “page” in Oncoscape is executed as an Angular directive.  These directives are associated with urls in this file.
 Learn More: https://angular-ui.github.io/ui-router/ 
* index.module.js - Contains all external / vendor supplied Angular.JS modules that are used in Oncoscape.  Examples include ngRouter, ngTouch, ngResources and ui.bootstrap. 
Learn More: https://docs.angularjs.org/guide/module 
* index.constant.js - Contains all constant variables used in application.  Automated testing prevents use of global scope in Angular modules.  To use 3rd party libraries like D3, Underscore and Jquery in Oncoscape they must be declared as constants.  Once registered these libraries can be included via dependency injection.
 Learn More: https://docs.angularjs.org/api/auto/service/$provide#constant 
* index.config.js - Contains configuration information for the application.
Learn More: https://docs.angularjs.org/guide/module 
* index.run.js - Contains bootstrap functions to run when starting up Oncoscape. 
Learn More: https://docs.angularjs.org/guide/module 

#### /Client/Src/App/Components
This directory contains all custom Angular Directives and Services that makeup Oncoscape.  There are no files in this directory.
  Learn More: https://docs.angularjs.org/guide/directive

#### /Client/Src/App/Components/***
Every directory under App/Components contains either Angular Directives, with the exception of /Oncoscape described below.

Inside every directory you will find three files with the same name as the containing folder.  These files are the html template, scss styles and javascript directive code for the component.  
* example.html -  Contains the html template for the directive.  Angular requires each html file has at most one root element.  To ensure there is no style collisions we ask that you include a class attribute on this element with the same name as the folder.  There are no additional requirements imposed by Oncoscape and the file should simply follow Angular conventions.

* example.scss  - Contains all the stylesheets for the component.  To avoid CSS collisions between directives we ask that all your style declarations follow one of two conventions:
1. Nest all styles inside a class declaration with the same name as the directory. Eg: .example{
		.class{}
		#id{}
		tagname{}
	} 
2. Begin your class or style names with the name of the directory followed by a dash.  Eg:  .example-class{} #example-id{}

* example.js  - Contains the javascript directive for your component.  To aid in readability we ask that you name your directives after the folder it is contained in with the prefix “os”.  Below is an example directive declaration.  Other than the name of the directive, Oncoscape does not impose any restrictions on directive development and should simply follow Angular best practices.    angular         .module(‘oncoscape')         .directive(‘osExample’, example); 

#### /Client/Src/App/Components/Oncoscape
Unlike the rest of the directories under App/Components folder, the Oncoscape directory does not include a directive.  Instead this folder is used to store Angular services, factories and providers.  At the time of this writing there are two files in this folder.

1. **oncoscape.api.service.js** . This file contains a user friendly api for interacting with Oncoscapes server.  Every function call defined in this service is asynchronous and returns an Angular Promise.  For a detailed list of available functions see the Oncoscape Service API below.  To invoke a call to the server simply inject ‘osApi’ into your directive, call a function, and implement a callback function.  For example:  osApi.getDataSetNames().then(   function(response){    // Handle Response });
 
2. **oncoscape.socket.provider.js**.  Oncoscape uses SockJS to communicate with the server.  The socket provider javascript file manages these communications and should not be used by any other file than the oncoscape.api.service.js.  The underlying message structure for oncoscape was developed by Paul Shannon and implements the Chinook protocol. 

## /r_modules
Currently, we use R packages to store data and perform computational analysis.  

Each dataset is an instance of the `SttrDataPackage` class, with molecular data organized into simple data.frames and matrices and the clinical histories represented by the `PatientHistory` class. The unit tests for each dataset are a great way to get familiar with the accessor functions - eg [dataPackages/TCGAgbm/inst/unitTests/test_TCGAgbm.R](https://github.com/FredHutch/Oncoscape/blob/develop/r_modules/dataPackages/TCGAgbm/inst/unitTests/test_TCGAgbm.R)

For computationally intensive  or complex analyses, there are separate R packages for performing these functions.  These are stored in [analysisPackages](https://github.com/FredHutch/Oncoscape/tree/develop/r_modules/analysisPackages/) and include methods such as PCA (principle component analysis) and PLSR (partial least squares regression).  Have a bioconductor or other tool you'd like to include?  Add it here!

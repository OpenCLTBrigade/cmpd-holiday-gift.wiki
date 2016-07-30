Welcome to the CMPD wiki!

# Developing for CMPD #

CMPD uses a mixture of various libraries and APIs. This document will discuss how these libraries and APIs mesh and how to use them to add-on to the existing system.

Before delving too deep into the framework check out the "[***Adding & Updating***](#adding--updating-php-libraries)" sections at the bottom to get a better feel for how to manage with the individual components of the system.

## Understanding the Framework ##

## Laravel ##

### File Structure ###

### Routes ###

### Controllers ###

### Views ###

## Creating a new Section ##

## Creating a list ##

## Creating a view ##

## Creating and updating a form ##

## Adding & Updating PHP Libraries ##

### Composer ###
[Composer](https://getcomposer.org/doc/00-intro.md) is a package manager for PHP, similar to pip, npm and bower. You can use it to install external PHP libraries and have them automatically include into the project. All libraries that have already been download can be viewed in the _composer.json_ file.

#### Installing new libraries ####
To install a new library, find the package you wish to install on [Packgist](https://packagist.org/) and execute `composer require [package-name]`. This will download and install the package to the folder _/vendor_. As long as the library supports it, you can now access it by its namespace throughout the project.

## Adding & Updating JS/CSS ##

### Gulp ###
[Gulp](https://github.com/gulpjs/gulp#what-is-gulp), as far as this project is concerned, is used to combine JavaScript and CSS into single files to be included as needed throughout the site. Every JS file and stylesheet that needs to be combine should be listed in _gulpfile.js_ in the project root directory. If you need to update a stylesheet or JS file, navigate to the root directory of the project and execute `gulp` in the command line.

For development purposes, for now, JavaScript should be developed inline or in a separate file that is loaded in on the page during development. Once development on that page is done the code should be merged into the main stylesheet or linked to in _gulpfile_.js and `gulp` should be execute.

### Bower ###
[Bower](https://bower.io/) is essentially _composer_, _npm_ or even _pip_ for the web. It's sole purpose is to make various JavaScript and style libraries easy to download and keep up-to-date. All libraries that have currently been download can be reviewed in the _bower.json_ file. This is syntactically similar to the _package.json_ files that NodeJS/NPM are known to use.

#### Installing new Libraries ####
To install a new library, find the package you wish to install on [Bower Search](https://bower.io/search/) and execute `bower install --save [package-name]`. This will download and install the package to the folder _/resources/assets/vendor_. By default it should install to _/bower\_components/_, but there is a hidden file `.bowerrc` that changes the default save path.

#### Compiling into assets ####
Now that your library is installed, edit `gulpfile.js` and add your file to the appropriate build section. Once you execute `gulp`, your library will be automatically included in the generated output.

### Common JavaScript & CSS files to modify ###
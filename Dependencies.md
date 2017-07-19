## SetRobot dependencies

Depending on the type of installation you choose it will be necessary to execute one or more commands on your terminal, in this guide you will check which commands are necessary for you to have setRobot fully functional in your development environment.

# Requirements
Make sure all dependencies have been installed before moving on:

*   [WordPress](https://wordpress.org/) >= 4.7
*   [PHP](http://php.net/manual/en/install.php) >= 5.6.4
*   [Composer](https://getcomposer.org/download/)
*   [Node.js](http://nodejs.org/) >= 6.9.x
*   [Bower](https://bower.io/#install-bower)
*   [Gulp])(http://gulpjs.com/)
*   [Yarn](https://yarnpkg.com/en/docs/install)

# Through packagist (recommended)

```
composer create-project 3runodesign/setrobot theme-name dev-master
```


# Through manual installation
If you prefer to download manually, you will need to run the commands:

```
$ composer install
$ yarn
$ bower install
```
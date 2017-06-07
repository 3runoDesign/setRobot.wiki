## Introduction
In this tutorial we will use [vagrant](https://www.vagrantup.com/) and [scotch box](https://box.scotch.io/) via [WP Distillery](https://github.com/Flurinduerst/WPDistillery), the goal is to introduce you into setRobot so you can create your own projects with it, read on and see how easy it is.

So let's get into the requirements...

### Requirements
* [vagrant](https://www.vagrantup.com/)
* [scotch box](https://box.scotch.io/)
* [WP Distillery](https://github.com/flurinduerst/WPDistillery)

Note: Just to save time and so, we are using scotch box and WP Distillery, but you are free to use any server for development, setRobot does not rely on these dependencies.

### First Steps

1. With vagrant and WPDistillery setup, cd into your wordpress installation themes folder (for this example: "public/wp-content/themes") and run this command to create a new setRobot project, remember to replace "your-theme-name" with your theme's name
```
composer create-project 3runodesign/setrobot your-theme-name dev-master
```
you will be asked for them local dev server url, just replace the default value if your dev url is different.
3. On your setRobot project folder, install setRobot node dependencies and bower dependencies with this command
```
yarn && bower i
```
4. Login into wordpress and get into the themes sections, you will see setRobot at the list, just enable it

### What we will be building

At this tutorial we will be migrating a html theme into a wordpress theme using setRobot, so get your hot chocolate or juice and let's go together.

In order to call setRobot functions you need to call the setRobot namespace ``` App\getImage('setrobot-function-name')```
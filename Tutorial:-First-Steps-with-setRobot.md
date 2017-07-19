## Introduction
In this tutorial we will use [vagrant](https://www.vagrantup.com/) and [scotch box](https://box.scotch.io/) via [WP Distillery](https://github.com/Flurinduerst/WPDistillery), the goal is to introduce you into setRobot so you can create your own projects with it, read on and see how easy it is.

So let's get into the requirements...

### Requirements
* [vagrant](https://www.vagrantup.com/)
* [scotch box](https://box.scotch.io/)
* [WP Distillery](https://github.com/flurinduerst/WPDistillery)

Note: Just to save time and so, we are using scotch box and WP Distillery, but you are free to use any server for development, setRobot does not rely on these dependencies.

### First Steps

1.  With vagrant and WPDistillery setup, cd into your wordpress installation themes folder (for this example: "public/wp-content/themes") and run this command to create a new setRobot project, remember to replace "your-theme-name" with your theme's name
    ```
    composer create-project 3runodesign/setrobot your-theme-name dev-master
    ```
    You will be prompted for some information such as **Theme Name**, **Theme URI**, **Description**, **Version**, **Author**, **Author URI** and **URL** you use to access the WP project.


1.  Login into wordpress and get into the themes sections, you will see setRobot at the list, just enable it

### What we will be building

At this tutorial we will be migrating a html theme into a wordpress theme using setRobot, so get your hot chocolate or juice and let's go together.
    
### Soon...
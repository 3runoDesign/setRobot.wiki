# Bower guide

<img align="right" height="300" src="http://bower.io/img/bower-logo.png">

setRobot is a powerful tool, but to utilize the most of it, you need to make use of one of its most powerful features, packages!

When migrating a theme, simply download your dependency packages through the bower as they will be loaded automatically, be sure to use the **--save** tag

The reason behind this is that you should separate your theme styles from vendor packages

## Package installation example

```
bower install weli --save
```

## Remove a default setRobot package

```
bower uninstall package-name --save
```

## Remove all default setRobot packages
To remove all packages that come with setRobot, open a terminal and run the following command
```
bower uninstall slick-carousel jquery-meiomask --save
```
## Remove setRobot scss packages
Will not use bourbon and some other tools that comes with setRobot? No problem, just run the following command
```
bower uninstall family.scss bourbon bootstrap-sass-grid
```

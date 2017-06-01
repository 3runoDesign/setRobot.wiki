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

### Understanding the folder structure

```
|-- repositories
    |-- .bowerrc
    |-- .codeclimate.yml
    |-- .csscomb.json
    |-- .editorconfig
    |-- .gitignore
    |-- .scss-lint.yml
    |-- .travis.yml
    |-- Gulpfile.js
    |-- README.md
    |-- bower.json
    |-- composer.json
    |-- composer.lock
    |-- package.json
    |-- yarn.lock
    |-- app
    |   |-- activation.php
    |   |-- admin.php
    |   |-- filters.php
    |   |-- helpers.php
    |   |-- nav.php
    |   |-- post_types.php
    |   |-- setup.php
    |   |-- lib
    |       |-- SetRobot
    |           |-- Config.php
    |           |-- Container.php
    |           |-- PostCreateProject.php
    |           |-- Assets
    |           |   |-- JsonManifest.php
    |           |   |-- ManifestInterface.php
    |           |-- Template
    |               |-- Blade.php
    |               |-- BladeProvider.php
    |               |-- FileViewFinder.php
    |-- dist
    |   |-- assets.json
    |   |-- assets
    |       |-- css
    |       |   |-- main-68d0513de1.css
    |       |   |-- vendor-1e2d5d9e42.css
    |       |-- fonts
    |       |   |-- OpenSans-Light.ttf
    |       |   |-- OpenSans-Regular.ttf
    |       |   |-- OpenSans-Semibold.ttf
    |       |   |-- slick.eot
    |       |   |-- slick.svg
    |       |   |-- slick.ttf
    |       |   |-- slick.woff
    |       |   |-- twitter-icon.svg
    |       |-- js
    |           |-- customizer-0d6c07ff13.js
    |           |-- main-3fd84aa285.js
    |           |-- vendor-cebf6880ee.js
    |-- gulpTasks
    |   |-- config
    |   |   |-- browserSync.js
    |   |   |-- images.js
    |   |   |-- index.js
    |   |   |-- providers.js
    |   |   |-- scripts.js
    |   |   |-- scriptsStandalone.js
    |   |   |-- sprite.js
    |   |   |-- styles.js
    |   |   |-- svgSprite.js
    |   |   |-- templates.js
    |   |-- lib
    |   |   |-- repeatString.js
    |   |-- tasks
    |       |-- browsersync.js
    |       |-- build.js
    |       |-- clean.js
    |       |-- default.js
    |       |-- images.js
    |       |-- providers.js
    |       |-- scripts.js
    |       |-- scriptsProduction.js
    |       |-- sprite.js
    |       |-- styles.js
    |       |-- stylesProduction.js
    |       |-- svgSprite.js
    |       |-- templates.js
    |       |-- templatesWatch.js
    |       |-- watch.js
    |       |-- rev
    |           |-- index.js
    |           |-- rev-assets.js
    |           |-- rev-css.js
    |           |-- rev-js.js
    |           |-- rev-update-references.js
    |           |-- sizereport.js
    |           |-- update-html.js
    |-- post_types
    |   |-- .gitkeep
    |-- resources
    |   |-- functions.php
    |   |-- index.php
    |   |-- screenshot.png
    |   |-- style.css
    |   |-- assets
    |   |   |-- images
    |   |   |   |-- .gitkeep
    |   |   |-- js
    |   |   |   |-- customizer.js
    |   |   |   |-- main.js
    |   |   |   |-- partials
    |   |   |       |-- .gitkeep
    |   |   |-- sass
    |   |   |   |-- _breakpoints.scss
    |   |   |   |-- _setting-grid.scss
    |   |   |   |-- _variables.scss
    |   |   |   |-- main.scss
    |   |   |   |-- base
    |   |   |   |   |-- _base.scss
    |   |   |   |   |-- _buttons.scss
    |   |   |   |   |-- _forms.scss
    |   |   |   |   |-- _layout.scss
    |   |   |   |   |-- _lists.scss
    |   |   |   |   |-- _media.scss
    |   |   |   |   |-- _tables.scss
    |   |   |   |   |-- _typography.scss
    |   |   |   |   |-- _variables.scss
    |   |   |   |-- core
    |   |   |   |   |-- reset.scss
    |   |   |   |   |-- wordpress.scss
    |   |   |   |-- helper
    |   |   |   |   |-- _align.scss
    |   |   |   |   |-- _bottons.scss
    |   |   |   |   |-- _common.scss
    |   |   |   |   |-- _grid.scss
    |   |   |   |   |-- _image.scss
    |   |   |   |   |-- _select.scss
    |   |   |   |-- modules
    |   |   |   |   |-- burger-menu.scss
    |   |   |   |   |-- footer.scss
    |   |   |   |   |-- geral.scss
    |   |   |   |   |-- header.scss
    |   |   |   |   |-- navigation.scss
    |   |   |   |-- vendor
    |   |   |       |-- .gitkeep
    |   |   |-- sprite
    |   |       |-- .gitkeep
    |   |-- views
    |       |-- 404.blade.php
    |       |-- front-page.blade.php
    |       |-- home.blade.php
    |       |-- index.blade.php
    |       |-- page.blade.php
    |       |-- layouts
    |       |   |-- app.blade.php
    |       |-- partials
    |           |-- comments.blade.php
    |           |-- content-page.blade.php
    |           |-- content-search.blade.php
    |           |-- content-single.blade.php
    |           |-- content.blade.php
    |           |-- entry-meta.blade.php
    |           |-- footer-script.blade.php
    |           |-- footer.blade.php
    |           |-- head.blade.php
    |           |-- header.blade.php
    |           |-- nav-menu.blade.php
    |           |-- page-header.blade.php
    |-- vendor
```

In order to call setRobot functions you need to call the setRobot namespace ``` App\getImage('')```
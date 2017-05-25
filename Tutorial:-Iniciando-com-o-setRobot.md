## Introduction
In this tutorial we will use [vagrant] (https://www.vagrantup.com/) and [scotch box] (https://box.scotch.io/) via [WP Distillery] (https://github.com/Flurinduerst/WPDistillery), the goal is to introduce you into setRobot so you can create your own projects with it, read on and see how easy it is.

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
3. On your setRobot project folder, install setRobot node dependencies with this command
```
yarn
```
4. Login into wordpress and get into the themes sections, you will see setRobot at the list, just enable it

### What we will be building

At this tutorial we will be migrating a html theme into a wordpress theme using setRobot, so get your hot chocolate or juice and let's go together.

### Understanding the folders structure

|-- repositories
    |-- .editorconfig
    |-- .eslintrc
    |-- .gitattributes
    |-- .gitignore
    |-- .travis.yml
    |-- CHANGELOG.md
    |-- LICENSE.md
    |-- README.md
    |-- composer.json
    |-- composer.lock
    |-- package.json
    |-- phpcs.xml
    |-- yarn.lock
    |-- .github
    |   |-- CONTRIBUTING.md
    |   |-- ISSUE_TEMPLATE.md
    |-- app
    |   |-- admin.php
    |   |-- filters.php
    |   |-- helpers.php
    |   |-- setup.php
    |   |-- lib
    |       |-- Sage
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
    |-- resources
    |   |-- functions.php
    |   |-- index.php
    |   |-- screenshot.png
    |   |-- style.css
    |   |-- assets
    |   |   |-- config.json
    |   |   |-- build
    |   |   |   |-- .eslintrc
    |   |   |   |-- config.js
    |   |   |   |-- public-path.js
    |   |   |   |-- webpack.config.js
    |   |   |   |-- webpack.config.optimize.js
    |   |   |   |-- webpack.config.watch.js
    |   |   |   |-- util
    |   |   |       |-- addHotMiddleware.js
    |   |   |       |-- assetManifestsFormatter.js
    |   |   |-- fonts
    |   |   |   |-- .gitkeep
    |   |   |-- images
    |   |   |   |-- .gitkeep
    |   |   |-- scripts
    |   |   |   |-- customizer.js
    |   |   |   |-- main.js
    |   |   |   |-- routes
    |   |   |   |   |-- about.js
    |   |   |   |   |-- common.js
    |   |   |   |   |-- home.js
    |   |   |   |-- util
    |   |   |       |-- Router.js
    |   |   |       |-- camelCase.js
    |   |   |-- styles
    |   |       |-- main.scss
    |   |       |-- common
    |   |       |   |-- _global.scss
    |   |       |   |-- _variables.scss
    |   |       |-- components
    |   |       |   |-- _buttons.scss
    |   |       |   |-- _comments.scss
    |   |       |   |-- _forms.scss
    |   |       |   |-- _wp-classes.scss
    |   |       |-- layouts
    |   |           |-- _footer.scss
    |   |           |-- _header.scss
    |   |           |-- _pages.scss
    |   |           |-- _posts.scss
    |   |           |-- _sidebar.scss
    |   |           |-- _tinymce.scss
    |   |-- views
    |       |-- 404.blade.php
    |       |-- index.blade.php
    |       |-- page.blade.php
    |       |-- search.blade.php
    |       |-- single.blade.php
    |       |-- template-custom.blade.php
    |       |-- layouts
    |       |   |-- app.blade.php
    |       |-- partials
    |           |-- comments.blade.php
    |           |-- content-page.blade.php
    |           |-- content-search.blade.php
    |           |-- content-single.blade.php
    |           |-- content.blade.php
    |           |-- entry-meta.blade.php
    |           |-- footer.blade.php
    |           |-- head.blade.php
    |           |-- header.blade.php
    |           |-- page-header.blade.php
    |           |-- sidebar.blade.php
    |-- vendor

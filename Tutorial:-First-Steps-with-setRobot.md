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

To add a custom post type to setRobot you need to create a file on ```post_types``` folder then call it on the ```app/post_types.php``` end function array, for example:

Create the file ```top``` in the **post_types** directory then call it on ```app/post_types.php```

```app/post_types.php``` Before

```
<?php

namespace App;

if (! defined('ABSPATH')) { header('Location: /'); exit; }

add_action('after_setup_theme', function () {
    $setrobot_error = function ($message, $subtitle = '', $title = '') {
        $title = $title ?: 'SetRobot &rsaquo; Error';
        $footer = '<a href="https://github.com/3runoDesign/setRobot/issues">Issues</a>';
        $message = "<h1>{$title}<br><small>{$subtitle}</small></h1><p>{$message}</p><p>{$footer}</p>";
        wp_die($message, $title);
    };

    array_map(function ($file) use ($setrobot_error) {
        $file = "../post_types/{$file}.php";
        if (!locate_template($file, true, true)) {
            $setrobot_error(sprintf('Error locating <code>%s</code> for inclusion.', $file), 'File not found');
        }
    }, ['']);
});

```

```app/post_types.php``` After

```
<?php

namespace App;

if (! defined('ABSPATH')) { header('Location: /'); exit; }

add_action('after_setup_theme', function () {
    $setrobot_error = function ($message, $subtitle = '', $title = '') {
        $title = $title ?: 'SetRobot &rsaquo; Error';
        $footer = '<a href="https://github.com/3runoDesign/setRobot/issues">Issues</a>';
        $message = "<h1>{$title}<br><small>{$subtitle}</small></h1><p>{$message}</p><p>{$footer}</p>";
        wp_die($message, $title);
    };

    array_map(function ($file) use ($setrobot_error) {
        $file = "../post_types/{$file}.php";
        if (!locate_template($file, true, true)) {
            $setrobot_error(sprintf('Error locating <code>%s</code> for inclusion.', $file), 'File not found');
        }
    }, ['top']);
});
```
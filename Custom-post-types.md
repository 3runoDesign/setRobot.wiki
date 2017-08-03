## Working with custom post types

To add a custom post_type to setRobot, you need to create a file in the `post_types /` folder, such as `cpt-cars.php` and the file will [automatically be included](https://github.com/3runoDesign/setRobot/blob/master/app/setup.php#L113).

Note: Remember to use ```cpt-post-type-name```

> Remembering that setRobot uses the class [PostTypes](https://github.com/jjgrainger/PostTypes) to facilitate the creation of CPT's.
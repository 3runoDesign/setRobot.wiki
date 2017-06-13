### Working with setRobot functions

In order to call setRobot functions you need to call the setRobot namespace ```App\```

Available functions:

* [getImage([String | image]) (load static images into theme files)](#image)
* [excerpt (get the post content excerpt)](#excerpt)

With php
```
<?php App\getImage('cute-pig') ?>
```

With blade (recommended)
```
{{ App\getImage('cute-pig') }}
```
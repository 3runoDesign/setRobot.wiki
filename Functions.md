### Working with setRobot functions

In order to call setRobot functions you need to call the setRobot namespace ```App\````

When I need to load a picture into my theme's file

With php
```
<?php App\getImage('cute-pig') ?>
```

With blade (recommended)
```
{{ App\getImage('cute-pig') }}
```
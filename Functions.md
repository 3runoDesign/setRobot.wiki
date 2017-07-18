# Working with setRobot functions

In order to call setRobot functions you need to call the setRobot namespace ```App\```

Available functions:

* [getImage([String | image])](#image)
* [excerpt]([String | excerpt], [int | limit])

# Image
Loading images into setRobot theme is easy, just pass the picture name and you're ready to go!
Note: In order to work you need compile your files first, although you will not be allowed to use these images.

With php
```
<?php App\getImage('cute-pig') ?>
```

With blade (recommended)
```
{{ App\getImage('cute-pig') }}
```

# Excerpt
At some point you will need the summarized content of a post, and this is where you use the excerpt function.

With php
```
<?php App\excerpt('excerpt', [ int | limit ]); ?>
```

With blade (recommended)
```
{{ App\excerpt('excerpt', [ int | limit ]) }}
```
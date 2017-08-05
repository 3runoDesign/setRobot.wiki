## Loading external scripts

### [Bower (Recommended for libraries like bootstrap)](https://github.com/3runoDesign/setRobot/wiki/Bower)


### Manual (Recommended for custom script files)
Place your script files on `resources/assets/js/vendor` or `resources/assets/js/partials` Then load into the beggining of your theme main script **main.js** file using this scheme:

```
import "partials/script-name";
```
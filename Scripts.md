## Loading external scripts

### Bower (Recommended for libraries like bootstrap)
```
Bower i package-name --save
```
### Manual (Recommended for custom script filés)
Place your script files on **resources/assets/js/** Then load into the beggining of your theme main script **main.js** file using this scheme:
```
//= script-name.js
```
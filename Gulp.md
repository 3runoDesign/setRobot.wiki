## Using gulp on setRobot

Main tasks:
* ```gulp build``` #Compilação normal para produção
* ```gulp build --p``` #Compilação minificada para produção
* ```gulp build --production``` #Compilação minificada para produção
* ```gulp cw``` #Tarefas para durante o desenvolvimento

Available tasks:

* cw
* scripts
* styles
* sprite
* images
* fonts
* clean
* build

# cw
Start Browsersync server to your wordpress dev theme website.
```
gulp cw
```
# scripts
Compile only scripts files into the dist folder.
```
gulp scripts
```
# styles
Compile only styles files into the dist folder.
```
gulp styles
```
# sprite
Compile only sprites files into the dist folder.
```
gulp sprite
```
# images
Compile only images files into the dist folder.
```
gulp images
```
# fonts
Compile only fonts files into the dist folder.
```
gulp fonts
```
# clean
Delete all files on the dist folder.
```
gulp clean
```
# build
Compile all theme resource files into the dist folder without **browsersync**
```
gulp build
```
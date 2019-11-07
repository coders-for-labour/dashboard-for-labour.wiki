Instructions for getting a development environment set up

git clone https://github.com/coders-for-labour/dashboard-for-labour.git

make sure that you are on feature/working-state branch
```javascript
install gulp globally

npm install gulp-cli -g
```
inside of your project root directory change directory to node-app

after that ``` npm install ``` to fetch all the dependencies, you can also run gulp build at that point.

go back to the root directory and change directory to polymer-app

after that ``` npm install ``` to fetch all the dependencies inside polymer-app.
next you will need to install bower (``` bower install ```), then you can run gulp build

----------

1- inside polymer-app directory you will need to create a log folder.

2- inside nginx folder you will need to create nginx configue file ( example: d4lb.conf )
copy to content of example.conf into your nginx configue file. You will need to change the access_log, error_log and root paths by changing /pathtoproject/ to the actual path on your machine.

3- create .development.env file in the root directory of your project.
you will be provided with the content of the enviroment file.
after recieving the content you will need to rebuild polymer-app (``` gulp build ``` inside polymer-app directory).
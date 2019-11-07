Instructions for getting a development environment set up.

First thing to do is to clone the repository to your machine using the command below.

``` git clone https://github.com/coders-for-labour/dashboard-for-labour.git ```

You will need to install gulp and bower globally.
```
npm install gulp-cli -g

npm install -g bower
```
Using the terminal navigate to your project directory and then go to node-app directory and run``` npm install ```to fetch all the dependencies, you can also run ``` gulp build ```.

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
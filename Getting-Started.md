Instructions for getting a development environment set up.

First thing to do is to clone the repository to your machine.

``` git clone https://github.com/coders-for-labour/dashboard-for-labour.git ```

Then you will need to install gulp and bower globally.
```
npm install gulp-cli -g

npm install bower -g
```
To run the app locally on your machine you will need to run node-app and polymer-app.

### node-app
Using the terminal navigate to your project directory and then go to node-app directory and run``` npm install ```to fetch all the dependencies, you can also run ``` gulp build ```.

After npm finishes installing, navigate back to the root directory and then to polymer-app directory then run ``` npm install ``` to fetch all the dependencies inside polymer-app.

Next you will need to install bower (``` bower install ```), then you can run gulp build.

----------

1- Inside polymer-app directory you will need to create a log folder.

2- Inside nginx folder you will need to create nginx configue file ( example: d4lb.conf ).
Copy to content of example.conf into your nginx configue file. You will need to change the access_log, error_log and root paths by changing /pathtoproject/ to the actual path on your machine.

3- Create .development.env file in the root directory of your project.
Contact us and you will be provided with the content of the enviroment file.

After recieving the content you will need to rebuild polymer-app (``` gulp build ``` inside polymer-app directory).
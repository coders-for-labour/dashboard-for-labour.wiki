## Background
Dashboard for labour consists of four major components:
1. Buttress instance.
2. Redis instance
3. Node process.
4. Polymer app.

### Buttress

We use buttress to handle data storage for the app. We have created a dev buttress instance to do all the work and you will need to get the right values of the variable of the environment file to be able to run the app,so please contact us to get the content of the said file. But feel free to create your own buttress instance and assign the variables of the environment file with the right values, however, it is a complicated process to create a dev buttress instance so we would recommend that you contact us to get the right content and start with development right away.

Here is the link for buttress: https://github.com/wearelighten/buttress-js

### Redis

Redis is required for local data storage. You may install Redis using your OS' preferred method here: https://redis.io/

### Node

Node is handling the authentication, connecting twitter, etc.

### Polymer

Polymer is for the front-end development which is used to render the browser content. 

## Installation

First thing to do is to fork the dashboard-for-labour repository to your github account then clone it.

``` git clone https://github.com/"your-username"/dashboard-for-labour.git ```

Then you will need to install gulp and bower globally.
```
npm install gulp-cli -g

npm install bower -g
```
### Setting-up node-app and polymer-app
#### node-app
Navigate to node-app directory and run``` npm install ```to fetch all the dependencies, also you will have to run ``` gulp build ```.

#### polymer-app
Navigate to polymer-app directory then run ``` npm install ``` to fetch all the dependencies inside polymer-app. Next you will need to ``` bower install ``` to fetch all the bower dependencies, then you have to run ``` gulp build```.

## Configuration
You will need a web server to serve the static files as well as a node process to run the app.
We use nginx to serve the files. But feel free to use any other web server, however, you will have to configure it yourself.

### Nginx
In order to run the app locally on your machine using nginx follow the steps below:
#### For Linux
1. Inside nginx folder you will need to create nginx configue file ( example: d4lb.conf ).
Copy the content of example.conf into your nginx configue file. You will need to change the access_log, error_log and root paths by changing /pathtoproject/ to the actual path on your machine.
[I'm an inline-style link]
2. You will need to add the server_name "local.dashboard.forlabour.com" to your hosts file.
(example: 127.0.0.1         local.dashboard.forlabour.com).

3. Create a symbolic link of the nginx.conf file in your nginx sites-enabled folder.

4. Create .development.env file in the root directory of your project.
Contact us and you will be provided with the content of the environment file.

5. Inside polymer-app directory you will need to create a log folder.

6. You will need to test nginx ```nginx -t```, then reload nginx ```service nginx reload```.

#### For Windows
Can someone please write the equivalent steps for WindowsOS.

#### For MacOS

1. Install [Homebrew](https://brew.sh/)

2. Install nginx: ```brew install nginx```

3. Inside nginx folder you will need to create nginx configure file ( example: d4lb.conf ).
Copy the content of example.conf into your nginx configure file. You will need to change the access_log, error_log and root paths by changing /pathtoproject/ to the actual path on your machine.
[I'm an inline-style link]

3. You will need to add the server_name "local.dashboard.forlabour.com" to your /etc/hosts file.
(example: 127.0.0.1         local.dashboard.forlabour.com).

4. Ensure your /etc/hosts file changes are applied: ```sudo killall -HUP mDNSResponder```

5. Create a symbolic link of the nginx.conf file in your nginx sites-enabled folder.

6. Create .development.env file in the root directory of your project.
Contact us and you will be provided with the content of the environment file.

7. Inside polymer-app directory you will need to create a log folder.

8. To have launchd start nginx now and restart at login:
  ```brew services start nginx```
   Or, if you don't want/need a background service you can just run:
  ```nginx```

Note That: after finishing these steps you will be able to go to your local url [local.dashboard.forlabour.com](#) and you should see the home page of the dashboard but you will not have access to the other pages because you do not have the node process running.

### Polymer app
After receiving the content file of the environment file and copying it into your environment file.

```
D4L_SERVER_ID=

D4L_SESSION_SECRET=

D4L_APP_PATH=

D4L_TEAM_API_URL=

D4L_TEAM_API_TOTP_KEY=

D4L_FB_APP_ID=

D4L_FB_APP_SECRET=

D4L_TWFY_API_KEY=

D4L_CDN_URL=

D4L_CDN_BUCKET=

D4L_BUTTRESS_PROTOCOL=

D4L_BUTTRESS_HOST=

D4L_BUTTRESS_API_TOKEN=

D4L_BUTTRESS_PUBLIC_ID=

D4L_REDIS_HOST=

D4L_REDIS_PORT=

D4L_TW_CONSUMER_KEY=

D4L_TW_CONSUMER_SECRET=

D4L_TW_ACCESS_TOKEN=

D4L_TW_ACCESS_TOKEN_SECRET=

D4L_GOOGLE_CLIENT_ID=

D4L_GOOGLE_CLIENT_SECRET=
```

You will need to set the D4L_APP_HOST to the domain you specified in your nginx configuration (i.e. ```local.dashboard.forlabour.com```). This ensures that authentication via social media will return you to the correct local URL.

You will also need to change the D4L_APP_PATH to the directory of your project (D4L_APP_PATH=/home/"your_username"/projects/dashboard-for-labour), then you will have to rebuild the polymer-app. Navigate to polymer-app directory and run ``` gulp build ```.

### Node app
Next step is to navigate to node-app/src and then run ``` node app ```. Now if you go to your local url you will have access to the database and other pages and you will be able to see any changes you make to the code.

If you try to run the node-app without having the content of the environment file you will get an error.
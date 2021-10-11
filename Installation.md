Getting up and running requires just a few steps, but this can be tricky, depending on your platform and current environment. Please follow the directions for your environment.

# All environments

### First, make sure you are on Node 16 or above
You **must** have Node 16 or above installed.

Before running the engine, please check `node --version`
If you are using a node version below 16, please update or nothing will work. You will know you are having issues if you try to install at root and are getting dependency errors.

### Docker is your friend
You don't need to use Docker, but it will make your life much easier.
You can get it [here](https://docs.docker.com/).
If you don't wish to use Docker, you will need to setup mariadb and redis on your machine. You can find credentials in `xrengine/scripts/docker-compose.yml`

### Mediasoup is powerful, but not your friend
The vast majority of people get stuck on the mediasoup installation because it requires C++ source code to be compiled on your machine, which requires node-gyp and python and other dependencies.

*It is extremely important that you refer to these instructions before continuing*
https://mediasoup.org/documentation/v3/mediasoup/installation/

### Installing on Windows with WSL2
Note: **You must have WSL2 installed for these instructions to work**

First, open a wsl prompt. Then type these commands:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential
npm install -g node-gyp
npm config set python /usr/bin/python
PYTHON=python3 npm install
```

Please make sure you've followed everything in these instructions:
https://mediasoup.org/documentation/v3/mediasoup/installation/

### Installing on Native Windows
1. Add Env Variable
```
PUPPETEER_SKIP_DOWNLOAD='true'
```
2. install python 2 and add python installation directory path to 'path' env variable.

3. Install node js

4. install Visual studio community edition with build tools. follow next steps. If mediasoup will not installed properly then modify Visual studio setup to add c++ and Node.js support.

5. add environmental variable
```
GYP_MSVS_VERSION=<vs-year>
for example, GYP_MSVS_VERSION=2019
```

6. add path to MSbuild.exe (which is present into vs installation folder) into 'path' variable
for example:``` C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin```

7. remove mediasoup and mediasoup-client from every package.json. This will enable us to add all the dependencies except mediasoup, this way we can save time while dealing with mediasoup.

8. rename 'postinstall' to 'postinstall-1' so that it will not run after installing dependencies.

9. install all dependences using npm.

10. add back all removed mediasoup and mediasoup-client dependencies.

11. Rerun npm command to install dependencies to install newly added mediasoup and mediasoup-client dependencies.

12. If error persists then check for typos in evironment variables.

13. If you are on Windows, you can use docker-compose to start the scripts/docker-compose.yml file, or install mariadb and copy the login/pass and database name from docker-compose or .env.local -- you will need to create the database with the matching name, but you do not need to populate it

./start-db.sh only needs to be run once. If the docker image has stopped, start it again with:

```
    docker container start xrengine_db
```

## Easy setup
If you are lucky, this will just work. However, you will may encounter some issues. Make sure you are running Node 16, and check your dependencies.

```
cd path/to/xrengine
npm install
npm run dev
```

This will automatically setup (if necessary) and run redis/mariadb docker containers, and XRengine client/server/game-server instances.

In a browser, navigate to https://127.0.0.1:3000/location/test

The database seeding process creates a test empty location called 'test'. It can be navigated to by going to 'https://127.0.0.1:3000/location/test'

As of this writing, the cert provided in the xrengine package for local use is not adequately signed. Browsers will throw up warnings about going to insecure pages. You should be able to tell the browser to ignore it, usually by clicking on some sort of 'advanced options' button or link and then something along the lines of 'go there anyway'.

Chrome sometimes does not show a clickable option on the warning. If so, just type ```badidea``` or ```thisisunsafe``` when on that page. You don't enter that into the address bar or into a text box, Chrome is just passively listening for those commands.

## Advanced Setup

If you want to setup XREngine docker instances, client, server, and/or game-server manually, follow these directions. The advanced setup is recommended for all users, in order to understand more about everything that going on.

### 1.  Install your dependencies 
```
cd path/to/xrengine
npm install
```

You should not need to use sudo in any case.

Error with mediasoup?https://mediasoup.org/documentation/v3/mediasoup/installation/

### 2. Make sure you have a mysql database installed and running -- our recommendation is Mariadb. 
    
We've provided a docker container for easy setup:

```
cd scripts && sudo bash start-db.sh
```

This creates a Docker container of mariadb named xrengine_db. You must have docker installed on your machine for this script to work.
If you do not have Docker installed and do not wish to install it, you'll have to manually create a MariaDB server.
   
The default username is 'server', the default password is 'password', the default database name is 'xrengine', the default hostname is '127.0.0.1', and the default port is '3306'.
   
   Seeing errors connecting to the local DB? **Try shutting off your local firewall.**

### 3. Open a new tab and start the Agones sidecar in local mode

   ```
   cd scripts
   sudo bash start-agones.sh
   ```
   
   You can also go to vendor/agones/ and run
   
   ```./sdk-server.linux.amd64 --local```
   
   If you are using a Windows machine, run
   
   ```sdk-server.windows.amd64.exe --local```
   
   and for mac, run
   
   ```./sdk-server.darwin.amd64 --local```

### 4. Start the server in database seed mode

   Several tables in the database need to be seeded with default values.
   Run ```cd packages/server```, then run ```npm run dev-reinit-db```.
   After several seconds, there should be no more logging.
   Some of the final lines should read like this:
   ```Executing (default): SELECT 'id', 'name', 'sceneId', 'locationSettingsId', 'slugifiedName', 'maxUsersPerInstance', 'createdAt', 'updatedAt' FROM 'location' AS 'location' WHERE ('location'.'id' = '98cbcc30-fd2d-11ea-bc7c-cd4cac9a8d61') AND 'location'.'id' IN ('98cbcc30-fd2d-11ea-bc7c-cd4cac9a8d61'); Seeded```
   
    At this point, the database has been seeded. You can shut down the server with CTRL+C.

### 5. Local file server configuration
   If the .env.local file y ou have has the line 
   ```STORAGE_PROVIDER=local```
   then the scene editor will save components, models, scenes, etc. locally 
   (as opposed to storing them on S3). You will need to start a local server
   to serve these files, and make sure that .env.local has the line
   ```LOCAL_STORAGE_PROVIDER="localhost:8642"```.
   In a new tab, go to ```packages/server``` and run ```npm run serve-local-files```.
   This will start up ```http-server``` to serve files from ```packages/server/upload```
   on ```localhost:8642```.
   You may have to accept the invalid self-signed certificate for it in the browser;
   see 'Allow local file http-server connection with invalid certificate' below.

### 6. Open two/three separate tabs and start the API server, gameserverand client
   In /packages/server, run ```npm run dev``` which will launch the api server, game server and file server.
   If you are not using gameservers, you can instead run ```npm run dev-api-server``` in the api server.
   In the final tab, go to /packages/client and run ```npm run dev```.
   If you are on windows you need to use ```npm run dev-windows``` instead of ```npm run dev```.

### 7. In a browser, navigate to https://127.0.0.1:3000/location/test
   The database seeding process creates a test empty location called 'test'.
   It can be navigated to by going to 'https://127.0.0.1:3000/location/test'.
As of this writing, the cert provided in the XREngine package for local use is not adequately signed. You can create signed certificates and replace the default ones, but most developers just ignore the warnings. Browsers will throw up warnings about going to insecure pages. You should be able to tell the browser to ignore it, usually by clicking on some sort of 'advanced options' button or link and then something along the lines of 'go there anyway'.

### Admin System
You can administrate many features from the admin panel at https://localhost:3000/admin

How to make a user an admin:

Create a user at `/login`

Method 1: 

1. Run `npm run make-user-admin -- --id=[USER ID]` 
2. TODO: Improve with email/phone ID support

Method 2: 
1. Look up in User table and change userRole to 'admin' 
2. Dev DB credentials can be found here: packages/ops/docker-compose-local.yml#L42
3. Suggested: beekeeperstudio.io

Test user Admin privileges by going to `/admin`

## Editor System
The default XREngine installation includes an editor derived from Mozilla Spoke, located at the `/editor` route. You can create scenes and save them, then create locations which point to those scenes. These scenes will then appear at the `/location/[locationName]` route.

## Troubleshooting
### Invalid Certificate errors in local environment

As of this writing, the cert provided in the xrengine package for local use
is not adequately signed. Browsers will throw up warnings about going to insecure pages.
You should be able to tell the browser to ignore it, usually by clicking on some sort
of 'advanced options' button or link and then something along the lines of 'go there anyway'.

Chrome sometimes does not show a clickable option on the warning. If so, just
type ```badidea``` or ```thisisunsafe``` when on that page. You don't enter that into the
address bar or into a text box, Chrome is just passively listening for those commands.

### Allow gameserver address connection via installing local Certificate Authority
For more detailed instructions check: https://github.com/FiloSottile/mkcert

Short version (common for development process on Ubuntu):
1. `sudo apt install libnss3-tools`
2. `brew install mkcert` (if you don't have brew, check it's page: https://brew.sh/)
3. `mkcert --install`
4. navigate to `./certs` folder
5. mkcert -key-file key.pem -cert-file cert.pem localhost 127.0.0.1 ::1

### Allow local file http-server connection with invalid certificate

Open the developer tools in your browser by pressing ```Ctrl+Shift+i``` at the same time. Go to the 'Console'
tab and look at the message history. If there are red errors that say something like
```GET https://127.0.0.1:3030/socket.io/?EIO=3&transport=polling&t=NXlZLTa net::ERR_CERT_AUTHORITY_INVALID```,
then right-click that URL, then select 'Open in new tab', and accept the invalid certificate.

### Allow gameserver address connection with invalid certificate

The gameserver functionality is hosted on an address other than 127.0.0.1 in the local
environment. Accepting an invalid certificate for 127.0.0.1 will not apply to this address.
Open the dev console for Chrome/Firefox by pressing ```Ctrl+Shift+i``` simultaneously, and
go to the Console or Network tabs. 

If you see errors about not being able to connect to
something like ```https://192.168.0.81:3031/socket.io/?location=<foobar>```, right click on
that URL and open it in a new tab. You should again get a warning page about an invalid
certificate, and you again need to allow it.  

### AccessDenied connecting to mariadb

Make sure you don't have another instance of mariadb running on port 3306
```
    lsof -i :3306
```

On Linux, you can also check if any processes are running on port 3306 with
```sudo netstat -utlp | grep 3306```
The last column should look like ```<ID>/<something```
You can kill any running process with ```sudo kill <ID>```

### Error: listen EADDRINUSE :::3030

check which process is using port 3030 and kill
```
    killall -9 node
```

Or

```
    lsof -i :3030
	kill -3 <proccessIDfromPreviousCommand>
```

### 'TypeError: Cannot read property 'position' of undefined' when accessing /location/home
    As of this writing, there's a bug with the default seeded test location.
    Go to /editor/projects and open the 'Test' project. Save the project, and
    the error should go away.

### Weird issues with your database?
Try
```
npm run dev-reinit-db // in server package
```


## Docker

You can quickstart locally using docker, if you don't have node installed or just want to test the latest.

``` bash
## Build the image
docker build --tag xrengine .

## Run the image (deletes itself when you close it)
docker run -d --rm --name server -e "MYSQL_URL=mysql://server:password@db:3306/xrengine" -p "3030:3030"  xrengine

## Stop the server
docker stop server
```

## Download and install
First, clone the repo
``
git clone https://github.com/XRFoundation/XREngine
```

Then, check the installation [instructions](https://github.com/XRFoundation/XREngine/wiki/Installation)
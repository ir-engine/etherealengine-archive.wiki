### What is the main reason we developed XREngine, what are the things that XREngine fulfils?

We wanted to build a free, open, full-stack MMO engine that anyone could run for any reason, to host events, make games, show art, or have a community. There are plenty of platforms you can pay a bit of money to have a world, but you can't own it, you can't make it whatever you want.
When someone deploys XREngine they own all of their stack. They can make any kind of game or experience with no limits. And with the tech we're building now, users will be able to seamlessly travel through portals from my worlds to yours, on different servers, and have all their inventory and identity with them.

This technology is for everyone, but especially people who want to build or belong to a community.

### Why we are using docker here?
Docker simplifies the installation process by removing the need to setup and install MySQL/MariaDB and Redis

### Is it necessary to run the scripts in docker until Engine is running?
No, but you would need to deploy the database and Redis cache yourself (we can add instructions for this)

Why do we are setting environment variables on Windows machine?
There should be no need, it should be automatic. If we are having issues with localhost vs 127.0.0.1 then we need to solve this.

### Was is not possible to make it publish in a package for different platform, like unity unreal or any other engine?
Not particularly well to the web. This functionality was removed from Unreal Engine, and Unity support is... okay. Not great for what we're trying to build with WebXR. In the future these will just be more targets for us. We are not that attached to WebGL. We would love to be able to export full scenes and avatars from Unity and Unreal at first, and then later have our server connect to them directly as clients.

### As we are developing next generation for WebGL, what are the limitations for other platforms
We are using three.js, who is actively focused on moving to WebGPU.
The main limitation of other engines is that they don't have a good web native experience and won't integrate well into websites. Long term we see our front end WebGL client as just one client and we'd like clients in every engine

### In general other engines provides their own API server for everything while we are letting API server to be hosted on same server? This question is related to subscription model
We don't do subscriptions, we are not a platform. We make free open technology that people can use to make their own platforms.
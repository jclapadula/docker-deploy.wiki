If you have only your service and a Dockerfile, this page will help you deploy it successfully to Docker Deploy.

Note that a Dockerfile and a Docker Compose file are not the same thing. [Here](https://stackoverflow.com/a/45549372) you have more info about them.

## Pre-requirements
To be able to deploy your app, your will first need the following:
1. An app that runs.
2. A Dockerfile that builds your image properly
3. A [domain](https://en.wikipedia.org/wiki/Domain_name) where your app will be reached
4. An account in dockerdeploy.cloud

If something in this list is missing, go fix/get it first and then come back!

## Get your registry credentials
Your registry is where the image of your app is going to be stored. You have to push your image to a place where Docker Deploy can read it.  

First, login into dockerdeploy.cloud and click on Create.  
![Create](https://github.com/jclapadula/docker-deploy/assets/5720713/b673b506-4356-4e9e-9e07-f076e925e71c)

In the next screen, you will get access to your namespace, user and password for your registry.
Click Show registry credentials.  
![Show registry credentials](https://github.com/jclapadula/docker-deploy/assets/5720713/7c96e44a-c6e8-4795-a7e7-3241c13f1f7b)

Keep this data around as we will need it soon.

## Build and publish your image

Follow the instructions in this page [Deploying private images - Build in your PC](Deploying-private-images-%E2%80%90-Built-in-your-PC)

## Create your Compose file
Once your image is pushed to your private registry, you can continue to create your Compose file.
You can do it directly in the [Create Deployment](https://dockerdeploy.cloud/dashboard/deployments/create/) page on Docker Deploy.  

Fill the name of your deployment, the URL where it will be accessible, the size of the deployment (XS is a good to test it) and lastly your compose file.  

The minimum Docker Compose file will look like this:
```
services:
  app:
    # Replace yourNamespace with your namespace as shown in Docker Deploy
    image: registry.dockerdeploy.cloud/yourNamespace/yourapp
    ports:
      - "80:80"
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 1g
```
It says:
1. You have a service called "app", and it's image is `registry.dockerdeploy.cloud/yourNamespace/yourapp`.
2. Your app exposes the port 80 and it will be published also in the port 80 to the world. This notation is `host-port:container-port`. So if your app is exposing a different port, change the right part from "80" to the correct one.
3. You app is limited to 0.5 CPUs and 1 GB of memory. For more resources, pick a different Deployment size and adjust the values here.
  
Now you can click on Create.

## Deploy it
Now that your deployment is created your are missing only two things:
1. Add a DNS A record that points the URL you chosen for your app to the IP shown in your deployment page. 
2. Press "Deploy"

That's it, you app should be live now. If not, check if you missed something or [contact me](mailto:juan@dockerdeploy.cloud)
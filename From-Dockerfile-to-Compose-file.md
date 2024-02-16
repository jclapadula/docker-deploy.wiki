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

## Deploy it
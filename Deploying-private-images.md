## Introduction

In this page you will learn how to deploy your apps in Docker Deploy.  
But first, there are two very important things to mind:

*   How is your image built?
*   Where is your image stored?

### How is your image built?

Because we only support the ARM architecture (which allows us to offer such low prices), your docker image must be built for the arm64 platform. This means, your either need to build the image in a ARM machine, or use an emulator to build the right image.

### Where is your image stored?

For Docker Deploy to deploy your image, we need to be able to pull it. That's why you get a private repository from us (included in the account) to push your images, either from your CI/CD pipeline or directly from your computer.

## Build and push your image

### Build your image

Your image must be built for the arm64 architecture. You can do that by building the image using an emulator or building the image in an ARM computer. **It's worth noting that using an emulator is several times slower than building in a ARM machine.**

#### Building and publish from your computer

Read [here](Deploying-private-images-‐-Built-in-your-PC)

#### Building and publish from Github

Read [here](Deploying-private-images-‐-Built-in-Github)

## Reference your image

Now you only need to reference your image in your Docker Compose file:
![image](https://github.com/jclapadula/docker-deploy/assets/5720713/1c75ebb1-14a9-42d1-b9e0-fdb084bbdb1c)

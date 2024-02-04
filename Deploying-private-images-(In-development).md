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

If your computer is a **Mac with M processor**, then the images you build are already for the arm64 platform! That means you can just do use the [docker build](https://docs.docker.com/engine/reference/commandline/image_build) command

`docker build . --tag registry.dockerdeploy.cloud/yourNamespace/myapp`

  

If you have a **different computer** you can build the image by using an emulator. To install the arm64 emulator you have to execute the following command (as stated in the [Docker Official Docs](https://docs.docker.com/build/building/multi-platform/#qemu))

`docker run --privileged --rm tonistiigi/binfmt --install arm64`

Once the emulator is installed, you can build like always, but adding the \--platform linux/arm64 option

`docker build --platform linux/arm64 . --tag registry.dockerdeploy.cloud/yourNamespace/myapp`

  

Now that the image is built and in you local registry, is time to push it to the Docker Deploy registry. To login, use the credentials provided in the app.

`docker login registry.dockerdeploy.cloud/yourNamespace`  
`docker push registry.dockerdeploy.cloud/yourNamespace/myapp`

## Reference your image

...WIP
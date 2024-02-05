# Build the image
If your computer is a **Mac with M processor**, then the images you build are already for the arm64 platform! That means you can just do use the [docker build](https://docs.docker.com/engine/reference/commandline/image_build) command

`docker build . --tag registry.dockerdeploy.cloud/yourNamespace/myapp`

  
If you have a **different computer** you can build the image by using an emulator. To install the arm64 emulator you have to execute the following command (as stated in the [Docker Official Docs](https://docs.docker.com/build/building/multi-platform/#qemu))

`docker run --privileged --rm tonistiigi/binfmt --install arm64`

Once the emulator is installed, you can build like always, but adding the \--platform linux/arm64 option

`docker build --platform linux/arm64 . --tag registry.dockerdeploy.cloud/yourNamespace/myapp`

  
# Push the image
Now that the image is built and in you local registry, is time to push it to the Docker Deploy registry. To login, use the credentials provided in the app.

`docker login registry.dockerdeploy.cloud/yourNamespace`  
`docker push registry.dockerdeploy.cloud/yourNamespace/myapp`

  

Now you are ready to use your image in you deployment. [Back to the guide](Deploying-private-images)
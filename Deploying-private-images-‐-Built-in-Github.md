# Build with an emulator
You can use the first example in [this docs](https://docs.docker.com/build/ci/github-actions/multi-platform/) as base, but you have to change:
1. The credentials used in ```docker/login-action@v3```, so you use the Docker Deploy credentials.
2. Also in ```docker/login-action@v3``` you have to add ```registry: registry.dockerdeploy.cloud```.
3. In the ```docker/build-push-action@v5``` you only need the ```linux/arm64````platform
4. Dont forget to add the proper tag to your image so it's pushed to your private registry. In ```docker/build-push-action@v5``` you would have something like: ```tags: registry.dockerdeploy.cloud/youNamespace/myapp```

# Build using an ARM runner
ARM runners are still in beta in Github, but you can use a hosted runner to build in ARM.
The easiest (and very cheap) way to get an ARM runner is to use [BuildJet](https://buildjet.com/for-github-actions/docs/getting-started/run-your-first-workflow). You can probably start with the smallest runner: ```buildjet-2vcpu-ubuntu-2204-arm```
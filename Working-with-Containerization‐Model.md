![knight_photobash_practice_by_lovetina0726_dcnigc1-414w-2x](https://github.com/user-attachments/assets/4a211593-ce4f-4da8-9e7c-88850c7ad287)

# Instructions to use with Containerization-Model:

Just add a [Dockerfile](https://docs.docker.com/engine/reference/builder/) to the project's root directory using [base image](https://docs.docker.com/build/building/base-images/) that has the [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment) from [OpenJDK](https://en.wikipedia.org/wiki/OpenJDK).

***

### It works as below:

* `Local:` NO
* `Testing:` YES
* `Production:` YES

***

Parameter to be sent during building the image `-Dspring.profiles.active=${TARGET_DEPLOYMENT_ENVIRONMENT}`

***

[Template of a Dockerfile](https://github.com/muhamed-hassan/profiling/blob/master/dockerization/Dockerfile) for java apps to be used according to the use case on hand.

***

### How to [build a docker image](https://docs.docker.com/engine/reference/commandline/build/):

`docker build -t <imageName>:<tagNumber> --build-arg TARGET_DEPLOYMENT_ENVIRONMENT=[testing|production] <locationOfDockerfile>`

`<locationOfDockerfile>` is replaced with `. DOT` means the root directory of the project where the Dockerfile resides. So you need to point to this location on executing this command.

***

### How to [run a standalone docker image](https://docs.docker.com/engine/reference/commandline/run/):

`docker run --name <containerName> -d -p HOST_PORT:CONTAINER_PORT <imageName>:<tagNumber>`

In action you run them using the support of [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes) commands in both testing and production environment.

[Sample](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) of Kubernetes-commands in action.

***
***

![236137809-7199aeda-6b53-4c68-b196-287c42fc8f49](https://github.com/muhamed-hassan/profiling/assets/17825804/6c5d16bc-ba3e-4a18-90fc-2759a844ea09)

![236137830-62cce1b8-4ae6-448b-8887-85bfc403abe5](https://github.com/muhamed-hassan/profiling/assets/17825804/5ef5a1e9-c6bd-4775-b57e-8f8efdf618d0)


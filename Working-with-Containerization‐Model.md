# Instructions to use with Containerization-Model:

Just add a [Dockerfile](https://docs.docker.com/engine/reference/builder/) to the project's root directory using [base image](https://docs.docker.com/build/building/base-images/) that has the [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment) from [OpenJDK](https://en.wikipedia.org/wiki/OpenJDK).

***

### It works as below:

* `Local:` NO
* `Testing:` YES
* `Production:` YES

***

Parameter to be sent during app bootup `-Dspring.profiles.active=<targetDeloymentEnvironment>`

***

[Template of a Dockerfile](https://github.com/muhamed-hassan/profiling/blob/master/dockerization/Dockerfile) for java apps to be used according to the use case on hand.

***

### How to [build a docker image](https://docs.docker.com/engine/reference/commandline/build/):

`docker build -t <imageName>:<tagNumber> <locationOfDockerfile>`

`<locationOfDockerfile>` is replaced with `. DOT` means the root directory of the project where the Dockerfile resides. So you need to point to this location on executing this command.

***

### How to [run a docker image](https://docs.docker.com/engine/reference/commandline/run/):

`docker run --name <containerName> -it <imageName>:<tagNumber>`

This is useful for debugging purposes, but in action you run them using the support of [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes) commands in both testing and production environment.

[Sample](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) of Kubernetes-commands in action.



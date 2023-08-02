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
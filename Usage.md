**`Hint:`** 

* profiling-1.0.jar => [artifcatId](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L15) + "-" + [version](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L16) + ".jar"

* You have to configure JVM options in the IDE `if you want` to launch the app using it. Finally launch the app using the [**`main()`**](https://github.com/muhamed-hassan/profiling/blob/master/src/main/java/com/poc/Launcher.java)

* Generate the deployable package: `./mvnw clean package`

* Go (**[`CD -> Change Directory`](https://linuxcommand.org/lc3_man_pages/cdh.html)**) to `target` directory (folder), then switch to different profiles using the below mechanisms 

***
***

# Local profile: 

Run `profiling-1.0.jar` via terminal using this command: `java -jar -Dspring.profiles.active=local profiling-1.0.jar`

> **Endpoint request example:** 

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/resources
```

> **Endpoint response example:** 

```
{"activeProfile":"local","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://localhost:<DB_PORT>/<DB_NAME>"}
```

***

# Testing profile:

Run `profiling-1.0.jar` via terminal using this command: `java -jar -Dspring.profiles.active=testing profiling-1.0.jar`

> **Endpoint request example:** 

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/resources
```

> **Endpoint response example:** 

```
{"activeProfile":"testing","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://<DNS_OF_TESTING_HOST_SERVER>:<DB_PORT>/<DB_NAME>"}
```

***

# Production profile:

Run `profiling-1.0.jar` via terminal using this command: `java -jar -Dspring.profiles.active=production profiling-1.0.jar`

> **Endpoint request example:** 

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/resources
```

> **Endpoint response example:** 

```
{"activeProfile":"production","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://<DNS_OF_PRODUCTION_HOST_SERVER>:<DB_PORT>/<DB_NAME>"}
```

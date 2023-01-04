**`Hint:`** profiling-1.0.jar => [artifcatId](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L15) + "-" + [version](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L16) + ".jar"

**`Hint:`** You have to configure JVM options in the IDE to launch the app from it. Finally launch the app using the [**`main()`**](https://github.com/muhamed-hassan/profiling/blob/master/src/main/java/com/poc/Launcher.java).

`./mvnw clean package`

Go (**`CD -> Change Directory`**) to `target` directory (folder), then switch to different profiles using the below mechanisms 

> **Endpoint call example:** `curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/resources`

***
***

### Local profile

`java -jar -Dspring.profiles.active=local profiling-1.0.jar`

**Expected Output:** `{"activeProfile":"local","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://localhost:<DB_PORT>/<DB_NAME>"}`

***

### Testing profile

`java -jar -Dspring.profiles.active=testing profiling-1.0.jar`

**Expected Output:** `{"activeProfile":"testing","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://<DNS_OF_TESTING_HOST_SERVER>:<DB_PORT>/<DB_NAME>"}`

***

### Production profile

`java -jar -Dspring.profiles.active=production profiling-1.0.jar`

**Expected Output:** `{"activeProfile":"production","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://<DNS_OF_PRODUCTION_HOST_SERVER>:<DB_PORT>/<DB_NAME>"}`

**`Hint:`** 

* profiling-1.0.jar => [artifcatId](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L15) + "-" + [version](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L16) + ".jar"

* You have to configure JVM options in the IDE to launch the app from it. Finally launch the app using the [**`main()`**](https://github.com/muhamed-hassan/profiling/blob/master/src/main/java/com/poc/Launcher.java)

* Generate the deployable package: `./mvnw clean package`

* Go (**[`CD -> Change Directory`](https://linuxcommand.org/lc3_man_pages/cdh.html)**) to `target` directory (folder), then switch to different profiles using the below mechanisms 

***

> **Endpoint request example:** 

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/resources
```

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

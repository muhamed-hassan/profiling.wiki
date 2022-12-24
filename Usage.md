**`Hint:`** profiling-1.0.jar => [artifcatId](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L15) + "-" + [version](https://github.com/muhamed-hassan/profiling/blob/master/pom.xml#L16) + ".jar"

**`Hint:`** You have to configure JVM options in the IDE to launch the app from it. Finally launch the app using the [**`main()`**](https://github.com/muhamed-hassan/profiling/blob/master/src/main/java/com/poc/Launcher.java#L9).

`./mvnw clean package`

Go (**`CD -> Change Directory`**) to `target` directory (folder), then switch to different profiles using the below mechanisms 

**Used CURL Command**: `curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/resources`

***
***

### Local profile

`java -jar -Dspring.profiles.active=local profiling-1.0.jar`

![image](https://user-images.githubusercontent.com/17825804/206713979-d4ad6b2b-d8d7-4665-8d56-10a71b6d4a7a.png)

![image](https://user-images.githubusercontent.com/17825804/206715414-ef806660-3574-41b3-bedc-e4969561967e.png)

***

### Testing profile

`java -jar -Dspring.profiles.active=testing profiling-1.0.jar`

![image](https://user-images.githubusercontent.com/17825804/206714194-7b6259b8-0106-40e2-ab34-ab293a8fffae.png)

![image](https://user-images.githubusercontent.com/17825804/206715631-5425bf10-be5a-4123-977d-d07e6f2fc411.png)

***

### Production profile

`java -jar -Dspring.profiles.active=production profiling-1.0.jar`

![image](https://user-images.githubusercontent.com/17825804/206714342-3ea95f7c-f430-4fca-a326-d75f97b75d2e.png)

![image](https://user-images.githubusercontent.com/17825804/206715795-42aa1da1-5d80-43a7-9bae-e6446eedcef1.png)

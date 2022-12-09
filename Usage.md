`./mvnw clean package`

Go to `target` directory (folder), then switch to different profiles using the below mechanisms 

***
***

### Local profile

`java -jar -Dspring.profiles.active=local profiling-1.0.jar`

![image](https://user-images.githubusercontent.com/17825804/206713979-d4ad6b2b-d8d7-4665-8d56-10a71b6d4a7a.png)

***

### Testing profile

`java -jar -Dspring.profiles.active=testing profiling-1.0.jar`

***

### Production profile

`java -jar -Dspring.profiles.active=production profiling-1.0.jar`
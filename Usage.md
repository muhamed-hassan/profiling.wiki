`./mvnw clean package`

Go to `target` directory (folder), then switch to different profiles using the below mechanisms 


java -jar -Dspring.profiles.active=local profiling-1.0.jar

java -jar -Dspring.profiles.active=testing profiling-1.0.jar

java -jar -Dspring.profiles.active=production profiling-1.0.jar
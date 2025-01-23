![the_batman_wallpaper_hd_by_ruben111416_df9z1d8-fullview](https://github.com/user-attachments/assets/356c8698-833e-4f26-9f26-26eb56d05851)

# Instructions to use with Virtualization-Model:

* You have to configure [JVM](https://en.wikipedia.org/wiki/Java_virtual_machine) options in the IDE `if you want` to launch the app using it. Finally launch the app using the [**`main()`**](https://github.com/muhamed-hassan/profiling/blob/master/src/main/java/com/poc/Launcher.java)

![image](https://user-images.githubusercontent.com/17825804/214268335-be370918-9811-4d0c-b5d8-47399ecd8f25.png)
![image](https://user-images.githubusercontent.com/17825804/212466651-50978ab3-4e45-46b1-8fbc-fdd55e005744.png)

* Deployable package => profiling-1.0.jar
  - To generate the deployable package [packageName.jar] you need to run: 
    - [Maven Wrapper](https://maven.apache.org/wrapper/) => `./mvnw clean package`
    - [Maven](https://en.wikipedia.org/wiki/Apache_Maven) => `mvn clean package`
  - Go (**[`CD -> Change Directory`](https://linuxcommand.org/lc3_man_pages/cdh.html)**) to `target` directory (folder), then switch to different profiles using the below mechanisms 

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
> GET /v1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 14 Jan 2023 09:51:48 GMT
< {"activeProfile":"local","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://localhost:<DB_PORT>/<DB_NAME>"}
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
> GET /v1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 14 Jan 2023 09:52:55 GMT
< {"activeProfile":"testing","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://<DNS_OF_TESTING_HOST_SERVER>:<DB_PORT>/<DB_NAME>"}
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
> GET /v1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: application/json
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 14 Jan 2023 09:53:47 GMT
< {"activeProfile":"production","activeDbUrl":"jdbc:<DB_PRODUCT_NAME>://<DNS_OF_PRODUCTION_HOST_SERVER>:<DB_PORT>/<DB_NAME>"}
```

***
***

![232705560-d34ddc9f-2a07-4dab-9cfb-1b1982b4f10f](https://github.com/muhamed-hassan/profiling/assets/17825804/c80e2d3f-9372-40cb-a09e-2a0fb3f231e4)

![230327050-e6e30374-a387-4b9b-8ded-889d17f78b96](https://github.com/muhamed-hassan/profiling/assets/17825804/7c794675-26cf-448c-b97f-7f2c9479c975)


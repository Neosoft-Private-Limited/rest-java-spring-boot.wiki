Controllers are a central part of any REST API service. As such, we should have confidence they behave as intended for our application. **Automated tests** can provide us with this confidence and can detect errors before they reach production.


![AT1](https://user-images.githubusercontent.com/65208936/139207676-6f2ccaa6-6f8b-4511-877f-e80ec92fbd6f.png)

* **UI Testing** — These tests ensure that proper testing coverage for business logic, corner cases and component interactions with unit and integration tests.
* **Integration Testing** — These tests ensure that component interactions work as expected against external artifacts like databases and file system.
* **Unit Testing** — These tests ensure that individual components of the application work as expected.

**Integration testing** sits in the middle of the automated test pyramid and ensures individual modules and components in our code can be successfully connected to produce the expected behavior. For eg. we have a **testRegisterValid** method in AccountResourceIT class which located at /src/test/java/com.springboot.rest.web.rest and for that we have validate the user requirement like login,firstname,lastname,password etc.

![AT2](https://user-images.githubusercontent.com/65208936/139238232-b2cacc99-01c4-4a88-a284-f5740f23b850.png)


### Plugin
We have add plugins into the build.gradle file
    

      task integrationTest(type: Test) {
         useJUnitPlatform()
         description = "Execute integration tests."
         group = "verification"
         include "**/*IT*", "**/*IntTest*"
         testLogging {
             events 'FAILED', 'SKIPPED'
         }
         jvmArgs += '-Djava.security.egd=file:/dev/./urandom -Xmx256m'
         if (project.hasProperty('testcontainers')) {
               environment 'spring.profiles.active', 'testcontainers'
         }
         reports.html.enabled = false
     }



For Integration Testing You need to run command on terminal

     ./gradlew test integrationTest jacocoTestReport

### Unit Testing 
**Unit testing** plays a very important role in making the software more maintainable. Unit tests involve **_testing a part of an application in isolation from its infrastructure and dependencies_**. It tests one small piece of functionality in a microservice. The unit represents a unit of work – usually a single method in our code.

### Purposes of unit testing
The purposes of unit testing are:

* To segregate and test that each part of a program is working as expected.
* To increase confidence while modifying logic when maintaining code.
* To easily identify the defects in an application since unit testing data is closed to production.
* To verify the accuracy of each program unit.

### Steps to run Test Cases
1. Right click on **application** and click on **Run as** after that click on **JUnit Test** as shown in below,

![AT3](https://user-images.githubusercontent.com/65208936/139246493-8f836bb4-4be8-48f8-ad97-760d72af7cde.png)

2. This will display the list of test case methods.
![AT3](https://user-images.githubusercontent.com/65208936/139247632-d9b33de8-ec79-4193-a4e2-43fe8e8ef768.png)

### SonarCloud
We have also integrated it with **sonarCloud**. [Click here](https://sonarcloud.io/summary/new_code?id=NeoSOFT-Technologies_rest-java-spring-boot&pullRequest=115)  to **sign-in(through github account credentials)** to sonarCloud and go to **Coverage**.

![sonar lint](https://user-images.githubusercontent.com/65208936/139444446-5f7d7731-f905-4d19-8197-51a5a48b8b30.PNG)

It will show code coverage for that test case.

![sonar lint coverage](https://user-images.githubusercontent.com/65208936/139444433-b328194c-e9c9-4938-a1b0-9092e0edca98.PNG)

A **Continuous Integration(CI)** pipeline is a series of steps that must be performed in order to deliver a new version of software. **Continuous Integration** is a software development method where members of the team can integrate their work at least once a day. In this method, every integration is checked by an automated build to search the error.

### Stages of a CI Pipeline
* **Check-in/Source Code**
* **Build and Unit Test**
* **SonarQube**
* **Integration Test**

### CI Pipeline Workflow

![CIFlow](https://user-images.githubusercontent.com/65208936/139395850-711c7312-6ce8-4347-a9a2-1c4ac68a3aee.png)


### 1. **Check-in/Source Code**
**Check-in/Source Code** - In the source stage, CI pipeline is triggered by a code repository. Any change in the program triggers a notification to the CI tool that runs an equivalent pipeline.

These are the _All Workflows_, 

![CI1](https://user-images.githubusercontent.com/65208936/139397235-01733229-a969-4c96-ac53-54f827407372.png)


2. **Build and Unit Test**

**Build** - The stage where the application is compiled. This is the second stage of the CI/CD Pipeline in which you merge the source code and its dependencies. It is done mainly to build a runnable instance of software.

**Build running steps -**

![CI2](https://user-images.githubusercontent.com/65208936/139406719-ffc3ea9d-1a08-4191-9710-da6ac56e2917.png)

**CI Build And Analyze result** 

![CI2](https://user-images.githubusercontent.com/65208936/139407676-cf05cf67-b7b4-4b90-afe8-a0d073b3ebf4.png)


### 3. **SonarQube Analysis**
**SonarQube** is an Open Source tool for continuous inspection of code quality. SonarQube has a collection of rules to analyze source code at compile time to identify potential vulnerabilities, bugs, anti-patterns, refactoring and poor coding practices. 

**Sonar Scan running steps -** 

![CI2](https://user-images.githubusercontent.com/65208936/139411795-370ecaff-94f9-4111-9c77-279fc1771577.png)


**SonarScan Build and Analyze -**

![CI2](https://user-images.githubusercontent.com/65208936/139407676-cf05cf67-b7b4-4b90-afe8-a0d073b3ebf4.png)

### 4. **Integration Test**
**Integration Test** - Test Stage includes the execution of integration tests to validate the correctness of code and the behaviour of the software. This stage prevents easily reproducible bugs from reaching the clients. 

**Integration Test running steps -**

We have run **./gradlew test integrationTest jacocoTestReport** command on console

![CI4](https://user-images.githubusercontent.com/65208936/139414952-37e311fa-af8e-4926-a803-254f2f9f9719.png)

Build Result -**

![CI5](https://user-images.githubusercontent.com/65208936/139411795-370ecaff-94f9-4111-9c77-279fc1771577.png)

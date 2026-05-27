# Day7Project1 - Spring Boot Hello World

## Project Description

This is a basic REST API project developed using Java and Spring Boot.

The project demonstrates:

* Spring Boot setup
* REST Controller creation
* GET API implementation
* Embedded Apache Tomcat server usage
* Maven project structure

---

## Technologies Used

* Java 17
* Spring Boot 3.2.3
* Maven
* Embedded Apache Tomcat

---

## Project Structure

```text
src
 └── main
     ├── java
     │    └── com.day7project1.helloworld
     │          ├── controller
     │          │      └── HelloController.java
     │          └── App.java
     └── resources
           └── application.properties
```

---

## API Endpoint

| Method | Endpoint | Description                 |
| ------ | -------- | --------------------------- |
| GET    | `/`      | Returns Hello World message |

---

## Sample Output

```text
Hello World
```

---

## How to Run the Project

### Clone the Repository

```bash
git clone <repository-url>
```

### Navigate to Project Folder

```bash
cd day7project1
```

### Run the Application

```bash
mvn spring-boot:run
```

---

## Access the Application

Open browser:

```text
http://localhost:8080
```

---

## Build JAR File

```bash
mvn clean package
```

Generated JAR file:

```text
target/day7project1-1.0-SNAPSHOT.jar
```

Run JAR:

```bash
java -jar target/day7project1-1.0-SNAPSHOT.jar
```

---

## Features

* REST API using Spring Boot
* Embedded Tomcat server
* Maven dependency management
* Lightweight starter project

---

## Author

Selvasri

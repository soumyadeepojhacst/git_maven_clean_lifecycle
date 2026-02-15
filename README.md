# Maven Clean & Site Lifecycle Practical

## Project Description
This is a simple Calculator application built using Maven.

---

## Maven Lifecycles

### 1️⃣ Clean Lifecycle
The Clean lifecycle is responsible for cleaning the project.

Command:
mvn clean

It deletes the target directory and removes previously compiled files.

Phases:
- pre-clean
- clean
- post-clean

Purpose:
To remove old build files before generating a new build.

---

### 2️⃣ Default Lifecycle
The Default lifecycle handles project build and deployment.

Common Commands:
- mvn compile
- mvn package
- mvn install

Phases include:
- validate
- compile
- test
- package
- verify
- install
- deploy

Purpose:
To build and package the project.

---

### 3️⃣ Site Lifecycle
The Site lifecycle generates project documentation.

Command:
mvn site

It creates documentation inside:
target/site/

---

## Conclusion

Clean lifecycle cleans old builds.
Default lifecycle builds the project.
Site lifecycle generates documentation.
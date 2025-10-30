## Run Using Maven Wrapper (mvnw)
If your project was created with Spring Initializr, it includes the Maven wrapper by default.

### 1. Open Command Prompt
Navigate to your project folder, e.g.:
```bash
cd /Users/zhamri/Documents/JavaProjects/MyTutorial-SpringBoot-CMS
```

### 2. Run the Application using `Maven Wrapper (mvnw)`
   - The mvnw (on macOS/Linux) or mvnw.cmd (on Windows) file is a small helper script that ensures you use the exact Maven version specified by the project.
   - It’s included in many Spring Boot projects by default, so contributors don’t need to install Maven globally.
```bash
./mvnw spring-boot:run
```
Equivalent to:
```bash
mvn spring-boot:run
```
>but using the wrapper ensures a consistent Maven setup.
>
   - Maven does the following:
     * Downloads dependencies (if not already cached)
     * Compiles your source code
     * Runs your Spring Boot app (calls the main method in your @SpringBootApplication class)
     * Starts the embedded server (e.g., Tomcat, Jetty, or Undertow)

### 3. Access the Application
Open your browser and go to:
```
http://localhost:8080
```


## Run Using Packaged JAR File
If you have already built your project (e.g., with mvn package), you can run the .jar file directly.

### 1. Build the Project
```bash
./mvnw clean package
```

### 2. Locate the JAR
The JAR file will be inside the target folder, e.g.:
```bash
target/helloworld-0.0.1-SNAPSHOT.jar
```

### 3. Run the JAR
```bash
java -jar target/helloworld-0.0.1-SNAPSHOT.jar
```

### 4. Access the Application  
Open your browser and go to:
```
http://localhost:8080
```

## Run Using IDE Terminal
If you are using VS Code, IntelliJ, or Eclipse, you can open the terminal inside the IDE and run:
```bash
./mvnw spring-boot:run
```
or
```bash
java -jar target/yourapp.jar
```

## Specify a Different Port
If you want to run the app on another port (e.g., 9090):
```bash
java -jar target/helloworld-0.0.1-SNAPSHOT.jar --server.port=9090
```

## To stop the app:
Press CTRL + C

## To check if it’s running:
Visit http://localhost:8080 or check the terminal output — you’ll see
```bash
Tomcat started on port(s): 8080
```




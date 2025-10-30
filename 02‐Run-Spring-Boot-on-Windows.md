### 1. Open Command Prompt (or PowerShell)
- Press `Win + R`, type `cmd`, and hit Enter.
- Then navigate to your Spring Boot project folder (example): 
```bash
cd C:\Users\zhamri\Documents\springboot-demo
```

### 2. Run the App Using Maven Wrapper (mvnw)
```cmd
mvnw.cmd spring-boot:run
```
✅ If successful, you’ll see logs like:
```bash
Tomcat started on port(s): 8080
Started Application in 4.321 seconds
```

### 3. Access the Application
Open your browser and go to:
```
http://localhost:8080
```

# Using Maven
### Option 1
If you have Maven installed globally and added to your PATH, you can run:
```bash
mvn spring-boot:run
```

### Option 2
If you have already built your project (mvnw.cmd clean package), you can run:
```bash
java -jar target\yourapp-0.0.1-SNAPSHOT.jar
```


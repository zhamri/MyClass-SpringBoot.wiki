### 🧱 1. Create a Dockerfile
Inside your Spring Boot project root, create a file named Dockerfile (no extension).
```dockerfile
# Step 1: Use an official OpenJDK image
FROM openjdk:17-jdk-slim

# Step 2: Set working directory inside container
WORKDIR /app

# Step 3: Copy the packaged JAR file into the container
COPY target/*.jar app.jar

# Step 4: Expose port 8080
EXPOSE 8080

# Step 5: Command to run the JAR file
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 🧰 2. Build the JAR
Before building the Docker image, make sure your JAR file exists:
```bash
./mvnw clean package
```
The JAR will appear in the target/ folder.


### 🐳 3. Build the Docker Image
Run this command from the same folder as your `Dockerfile`:
```bash
docker build -t springboot-demo .
```
You can replace `springboot-demo` with any name you prefer.


### ▶️ 4. Run the Container
```bash
docker run -d -p 8080:8080 --name springboot-container springboot-demo
```
* -d → run in background (detached mode)
* -p 8080:8080 → map container port to your host
* --name → assign a name to the container


### 🌐 5. Access Your Application
```
http://localhost:8080
```

### 6. Stop Container
```bash
docker stop springboot-container
```

### 7. Remove Container
```bash
docker rm springboot-container
```


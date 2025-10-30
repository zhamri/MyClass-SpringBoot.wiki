## If your app works locally, you can push it to `DigitalOcean` or `Docker Hub`

### 1. Tag the image
```bash
docker tag springboot-demo zhamri/springboot-demo:latest
```

### 2. Log in and push
```bash
docker login
docker push zhamri/springboot-demo:latest
```

### 3. Run on your DigitalOcean droplet
SSH into your droplet (via Termius or terminal):
```bash
docker pull zhamri/springboot-demo:latest
docker run -d -p 8081:8080 zhamri/springboot-demo:latest
```

### 4. Access the Application
Open your browser and go to:
```
http://<your-droplet-IP>:8081

```
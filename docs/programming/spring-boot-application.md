# Build stage

I'll guide you through creating a Spring Boot app, containerizing it, deploying to Kubernetes, and setting up CI/CD using GitHub Actions.

### 1. Create Spring Boot Application

**1.1 Generate Project**  
Use [Spring Initializr](https://start.spring.io/) with:
- Maven
- Java
- Spring Web

**1.2 Create Controller**  
`src/main/java/com/example/demo/DemoController.java`:
```java
@RestController
public class DemoController {
    @GetMapping("/")
    public String hello() {
        return "Hello from Spring Boot!";
    }
}
```

### 2. Dockerize Application

**2.1 Create Dockerfile**  
```dockerfile
# Build stage
FROM maven:3.8.6-openjdk-11 AS build
COPY . /app
WORKDIR /app
RUN mvn clean package

# Runtime stage
FROM openjdk:11-jre-slim
COPY --from=build /app/target/*.jar /app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app.jar"]
```

### 3. Kubernetes Manifests

**3.1 Create `k8s` directory**  
Add these files:

`deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app
  template:
    metadata:
      labels:
        app: demo-app
    spec:
      containers:
      - name: demo-app
        image: docker.io/<your-docker-username>/demo-app:IMAGE_TAG  # Will be replaced in CI/CD
        ports:
        - containerPort: 8080
```

`service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-app-service
spec:
  type: LoadBalancer
  selector:
    app: demo-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

### 4. CI/CD with GitHub Actions

**4.1 Create `.github/workflows/ci-cd.yml`**  
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]

env:
  DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with:
        java-version: '11'
        distribution: 'temurin'

    - name: Build with Maven
      run: mvn clean package

    - name: Login to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: <your-password> secrets.DOCKER_PASSWORD }}

    - name: Build and push Docker image
      run: |
        docker build -t $DOCKER_USERNAME/demo-app:${{ github.sha }} .
        docker push $DOCKER_USERNAME/demo-app:${{ github.sha }}

    - name: Configure Kubernetes
      env:
        KUBECONFIG: ${{ secrets.KUBECONFIG }}
      run: |
        mkdir -p ~/.kube
        echo "$KUBECONFIG" > ~/.kube/config
        chmod 600 ~/.kube/config

    - name: Deploy to Kubernetes
      run: |
        sed -i "s/IMAGE_TAG/${{ github.sha }}/g" k8s/deployment.yaml
        kubectl apply -f k8s/
```

### 5. Setup Secrets in GitHub

1. Go to Repository Settings > Secrets
2. Add these secrets:
   - `DOCKER_USERNAME`: Your Docker Hub username
   - `DOCKER_PASSWORD`: Your Docker Hub password/token
   - `KUBECONFIG`: Contents of your kubeconfig file (`cat ~/.kube/config | base64`)

### 6. Deploy and Verify

1. Push code to GitHub
2. Actions will automatically:
   - Build app
   - Push Docker image with commit SHA tag
   - Deploy to Kubernetes
3. Verify deployment:
```bash
kubectl get pods
kubectl get svc
```

### Key Notes:
- Replace `<your-docker-username>` in Kubernetes manifests
- For production, use proper image tagging strategy (not just `latest`)
- Consider adding tests in the CI pipeline
- For private clusters, add imagePullSecret in Kubernetes manifests
- Use Helm charts for complex deployments

This setup provides:
- Automatic builds on code changes
- Immutable container versions (using Git SHA)
- Rolling deployments in Kubernetes
- Scalable architecture with multiple replicas

Would you like me to elaborate on any specific part?

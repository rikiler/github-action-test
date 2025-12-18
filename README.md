# Spring Boot REST API with GitHub Actions

A simple Spring Boot REST API with CI/CD pipeline using GitHub Actions.

## Features

- RESTful API for User management (CRUD operations)
- Input validation
- Unit tests with MockMvc
- GitHub Actions CI/CD pipeline
- Docker support
- Health check endpoint

## API Endpoints

### Users API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users` | Get all users |
| GET | `/api/users/{id}` | Get user by ID |
| POST | `/api/users` | Create new user |
| PUT | `/api/users/{id}` | Update user |
| DELETE | `/api/users/{id}` | Delete user |
| GET | `/api/users/health` | Health check |

### Health Check
- GET `/actuator/health` - Application health status

## Running Locally

### Prerequisites
- Java 17 or higher
- Maven 3.6+

### Run the application

```bash
# Using Maven
mvn spring-boot:run

# Or run the JAR
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

The API will be available at `http://localhost:8080`

## Testing the API

### Get all users
```bash
curl http://localhost:8080/api/users
```

### Get user by ID
```bash
curl http://localhost:8080/api/users/1
```

### Create a new user
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice Johnson","email":"alice@example.com"}'
```

### Update a user
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"John Updated","email":"john.updated@example.com"}'
```

### Delete a user
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## Running Tests

```bash
mvn test
```

## Docker

### Build Docker image
```bash
docker build -t spring-boot-demo .
```

### Run Docker container
```bash
docker run -p 8080:8080 spring-boot-demo
```

## GitHub Actions Workflows

This project includes two GitHub Actions workflows:

### 1. Basic CI (`ci.yml`)
- Triggers on push/PR to main and develop branches
- Builds the project
- Runs tests
- Generates test reports

### 2. Advanced CI/CD (`advanced-ci-cd.yml`)
- Runs tests with coverage
- Builds the application
- Creates Docker image and pushes to GitHub Container Registry
- Runs security scans

## Setting Up GitHub Actions

1. **Create a new repository on GitHub**
2. **Push this code to your repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

3. **GitHub Actions will automatically run** when you push to main/develop branches

4. **View workflow runs:**
   - Go to your repository on GitHub
   - Click on "Actions" tab
   - See your workflows running

## Workflow Features

### Basic CI Workflow
- ✅ Automatic testing on every push
- ✅ Maven dependency caching
- ✅ Test result reporting

### Advanced CI/CD Workflow
- ✅ Multi-stage build (test → build → docker)
- ✅ Docker image creation
- ✅ Push to GitHub Container Registry
- ✅ Security vulnerability scanning
- ✅ Artifact uploads

## Enabling Docker Image Push

To enable Docker image pushing to GitHub Container Registry:

1. The workflow uses `GITHUB_TOKEN` which is automatically provided
2. Images will be pushed to `ghcr.io/YOUR_USERNAME/YOUR_REPO`
3. No additional secrets needed!

## Project Structure

```
spring-boot-demo/
├── .github/
│   └── workflows/
│       ├── ci.yml                    # Basic CI workflow
│       └── advanced-ci-cd.yml        # Advanced CI/CD workflow
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/
│   │   │   ├── DemoApplication.java
│   │   │   ├── controller/
│   │   │   │   └── UserController.java
│   │   │   ├── model/
│   │   │   │   └── User.java
│   │   │   └── service/
│   │   │       └── UserService.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/demo/
│           └── UserControllerTest.java
├── Dockerfile
├── pom.xml
└── README.md
```

## Next Steps

1. Add database integration (H2, PostgreSQL, MySQL)
2. Add authentication/authorization (Spring Security, JWT)
3. Add API documentation (Swagger/OpenAPI)
4. Add deployment steps (AWS, Azure, Heroku)
5. Add code coverage reports (JaCoCo)
6. Add performance tests (JMeter)

## License

MIT License

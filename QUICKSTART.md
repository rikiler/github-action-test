# Quick Start Guide - GitHub Actions with Spring Boot

## Step-by-Step Setup

### 1. Create GitHub Repository

```bash
# On GitHub.com, create a new repository (e.g., "spring-boot-demo")
# Then clone it locally or push existing code
```

### 2. Push Your Code

```bash
# Initialize git (if not already)
git init

# Add all files
git add .

# Commit
git commit -m "Initial Spring Boot app with GitHub Actions"

# Set main branch
git branch -M main

# Add remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/spring-boot-demo.git

# Push to GitHub
git push -u origin main
```

### 3. GitHub Actions Will Auto-Run!

Once you push, GitHub Actions will automatically:
- ✅ Detect the `.github/workflows/*.yml` files
- ✅ Start running your workflows
- ✅ Build, test, and package your application

### 4. View Your Workflows

1. Go to your GitHub repository
2. Click the **"Actions"** tab
3. See your workflows running in real-time!

---

## Understanding the Workflows

### Basic CI Workflow (`ci.yml`)

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to these branches

**What it does:**
1. Checks out your code
2. Sets up Java 17
3. Caches Maven dependencies (speeds up future builds)
4. Builds the project with Maven
5. Runs all tests
6. Generates test reports

**When to use:** For simple CI needs, quick feedback on every commit

---

### Advanced CI/CD Workflow (`advanced-ci-cd.yml`)

**Triggers:**
- Push to `main` branch
- Pull requests to `main`
- Manual trigger (workflow_dispatch)

**What it does:**
1. **Test Job:** Runs all tests, generates coverage
2. **Build Job:** Compiles and packages the JAR
3. **Docker Job:** Builds Docker image, pushes to GitHub Container Registry
4. **Security Job:** Scans for vulnerabilities

**When to use:** For production-ready CI/CD with Docker and security scanning

---

### Deployment Workflow (`deploy.yml`)

**Triggers:**
- Push to `main` → Staging & Production
- Push to `develop` → Development
- Manual trigger with environment selection

**What it does:**
1. Builds the application
2. Deploys to selected environment
3. Creates releases for production
4. Runs environment-specific health checks

**When to use:** When you want automated deployments to different environments

---

## Workflow File Breakdown

### Example: Basic CI Workflow

```yaml
name: Java CI with Maven

on:
  push:
    branches: [ main, develop ]  # When to run
  pull_request:
    branches: [ main, develop ]

jobs:
  build:                         # Job name
    runs-on: ubuntu-latest       # OS to run on
    
    steps:
    - uses: actions/checkout@v4  # Checkout code
    
    - name: Set up JDK 17        # Setup Java
      uses: actions/setup-java@v4
      with:
        java-version: '17'
        distribution: 'temurin'
        cache: maven              # Cache Maven dependencies
    
    - name: Build with Maven
      run: mvn -B clean package   # Run Maven command
    
    - name: Run tests
      run: mvn test
```

---

## Customizing Your Workflows

### Change Java Version

```yaml
- name: Set up JDK 21
  uses: actions/setup-java@v4
  with:
    java-version: '21'  # Change to 21, 11, etc.
```

### Add Code Coverage Badge

1. Add JaCoCo plugin (already included in pom.xml)
2. Upload coverage to Codecov:

```yaml
- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v3
  with:
    files: ./target/site/jacoco/jacoco.xml
```

### Add Slack Notifications

```yaml
- name: Slack Notification
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
  if: always()
```

### Run Only on Specific File Changes

```yaml
on:
  push:
    paths:
      - 'src/**'
      - 'pom.xml'
```

---

## Common Issues & Solutions

### ❌ Tests Failing
**Solution:** Run tests locally first
```bash
mvn test
```

### ❌ Build Taking Too Long
**Solution:** Enable caching (already configured)
```yaml
cache: maven  # Caches ~/.m2/repository
```

### ❌ Docker Push Failing
**Solution:** Ensure workflow has permissions
```yaml
permissions:
  contents: read
  packages: write
```

### ❌ Workflow Not Running
**Check:**
1. File is in `.github/workflows/` directory
2. File has `.yml` or `.yaml` extension
3. YAML syntax is correct (use YAML validator)
4. Branch name matches trigger configuration

---

## GitHub Actions Features

### Matrix Builds (Test Multiple Java Versions)

```yaml
strategy:
  matrix:
    java: [11, 17, 21]
steps:
  - uses: actions/setup-java@v4
    with:
      java-version: ${{ matrix.java }}
```

### Conditional Steps

```yaml
- name: Deploy
  if: github.ref == 'refs/heads/main'
  run: echo "Deploying..."
```

### Secrets Management

1. Go to Settings → Secrets and variables → Actions
2. Add secrets (e.g., `AWS_ACCESS_KEY`)
3. Use in workflow:
```yaml
env:
  AWS_KEY: ${{ secrets.AWS_ACCESS_KEY }}
```

### Artifacts (Save Build Output)

```yaml
- name: Upload JAR
  uses: actions/upload-artifact@v4
  with:
    name: application
    path: target/*.jar
```

---

## Next Steps

### 1. Add Database Tests
```yaml
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_PASSWORD: postgres
```

### 2. Deploy to Cloud
- **AWS:** Use `aws-actions/configure-aws-credentials`
- **Azure:** Use `azure/login`
- **Heroku:** Use `heroku/deploy-via-git`

### 3. Add Environment Protection Rules
1. Go to Settings → Environments
2. Add "production" environment
3. Require approvals before deployment

### 4. Monitor Your Workflows
- Check the Actions tab regularly
- Set up status badges in README
- Configure notifications

---

## Best Practices

✅ **Keep workflows fast** - Cache dependencies, run tests in parallel
✅ **Fail fast** - Run quick tests first
✅ **Use specific action versions** - `actions/checkout@v4` not `@main`
✅ **Don't store secrets in code** - Use GitHub Secrets
✅ **Test locally** - Ensure builds work before pushing
✅ **Use meaningful job names** - Easy to identify in UI
✅ **Add status badges** - Show build status in README

---

## Status Badge

Add this to your README.md:

```markdown
![CI](https://github.com/YOUR_USERNAME/spring-boot-demo/workflows/Java%20CI%20with%20Maven/badge.svg)
```

---

## Testing Locally (Optional)

Use **act** to test GitHub Actions locally:

```bash
# Install act
brew install act  # macOS
# or download from: https://github.com/nektos/act

# Run workflows locally
act push
```

---

## Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Maven Documentation](https://maven.apache.org/)
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions)

---

**Happy CI/CD! 🚀**

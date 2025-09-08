# oddball-code-challenge-repo-1757290401949-bergman-devops

# Coding Challenge

## Problem Description
Hello Josh! As a DevOps Engineer, you will be responsible for automating processes and ensuring that our infrastructure is robust and efficient. For this challenge, you will be working on a small project that simulates a simplified Continuous Integration/Continuous Deployment (CI/CD) pipeline using GitHub Actions and Docker. Your goal is to create a CI/CD workflow that builds a Docker image, runs tests, and deploys the application to a mock AWS environment.

## Requirements
1. Create a GitHub repository for your project.
2. Write a Dockerfile that sets up a simple Node.js application.
3. Create a GitHub Actions workflow (`.github/workflows/ci-cd.yml`) that:
   - Triggers on push to the `main` branch.
   - Builds the Docker image.
   - Runs tests (you will need to write a simple test script).
   - Deploys the Docker image to a mock AWS ECS environment (you can simulate this step).
4. Document your workflow in a `README.md` file, explaining how to setup and run the application, as well as the CI/CD process.

## Technical Specifications
- **Programming Language**: JavaScript (Node.js)
- **Containerization**: Docker
- **CI/CD Tool**: GitHub Actions
- **Mock AWS Environment**: Simulate the deployment step in your workflow.
- **Testing Framework**: You can use any testing framework compatible with Node.js (e.g., Mocha, Jest).

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline work as expected? Does the application build, test, and deploy correctly?
- **Code Quality**: Is the code well-written and maintainable? Are best practices followed in the Dockerfile and the CI/CD workflow?
- **Documentation**: Is the `README.md` file clear and comprehensive? Can someone set up and run your project easily based on your instructions?
- **Creativity**: Did you add any additional features or improvements to the CI/CD pipeline?

## Submission Instructions
1. Push your code to the GitHub repository you created.
2. Ensure all files are correctly structured and the pipeline runs without errors.
3. Submit the link to your GitHub repository in the designated submission form.

## Starter Code Files

### Dockerfile
```Dockerfile
# Use the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the application source code
COPY . .

# Expose the application port
EXPOSE 3000

# Command to run the application
CMD ["node", "app.js"]
```

### app.js
```javascript
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.get('/', (req, res) => {
    res.send('Hello World!');
});

// Simulating a bug: Uncomment the next line to cause an error
// app.get('/error', (req, res) => { throw new Error('This is a bug!'); });

app.listen(port, () => {
    console.log(`App listening at http://localhost:${port}`);
});
```

### test.js
```javascript
const assert = require('assert');
const request = require('supertest');
const app = require('./app'); // Ensure this exports the app

describe('GET /', function () {
    it('respond with Hello World!', function (done) {
        request(app)
            .get('/')
            .expect(200)
            .expect('Hello World!', done);
    });
});
```

### .github/workflows/ci-cd.yml
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: |
          docker build . -t my-app

      - name: Run tests
        run: |
          npm install
          npm test

      - name: Deploy to AWS
        run: |
          echo "Simulating deployment to AWS"
          # Add your deployment logic here
```

Good luck, Josh! We look forward to seeing your solution.
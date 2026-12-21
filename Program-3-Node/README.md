# Program - 3 (Node.js)
## Code a Dockerized Node.js Application

### Course
DevOps Automation (MCA2621A)

### Objective
Build and run a Dockerized Node.js (Express) web application by packaging only the production dependencies and application source code into a lightweight Alpine-based container.

### Project Structure
```text
Program-3-Node/
├── Dockerfile
├── package.json
├── src/
│   └── index.js
└── README.md


Step-by-Step Setup & Code
Step 1: Create Project Directory & Initialize package.json
Bash

mkdir -p Program-3-Node/src
cd Program-3-Node
npm init -y
npm install express

Step 2: Create Application Code (src/index.js)
JavaScript

const express = require('express');
const app = express();
const PORT = 5000;

app.get('/', (req, res) => {
  res.send('Hello from Dockerized Node.js App (Program 3)!');
});

app.listen(PORT, () => {
  console.log(`Node app running on port ${PORT}`);
});

Step 3: Create Dockerfile
Dockerfile

# Use the official lightweight Node.js 20 image based on Alpine Linux
FROM node:20-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy package.json (and package-lock.json if present) first to leverage Docker layer caching
COPY package*.json ./

# Install only production dependencies to keep the final image smaller
RUN npm install --only=production

# Copy only the application source code directory into the container
COPY src/ ./src/

# Document the port the Node.js application listens on
EXPOSE 5000

# Default command to start the Node.js server when the container launches
CMD ["node", "src/index.js"]

Execution Commands
Step 4: Build the Docker Image
Bash

docker build -t program-3-node .

Step 5: Run the Container
Bash

docker run -d -p 5000:5000 --name node-p3-container program-3-node

Step 6: Verify & Test the Application
Bash

docker ps
curl http://localhost:5000

Expected Output:
Plaintext

Hello from Dockerized Node.js App (Program 3)!

Or open http://localhost:5000 in your browser.
Step 7: Clean-Up Process
Bash

docker stop node-p3-container
docker rm node-p3-container
docker rmi program-3-node

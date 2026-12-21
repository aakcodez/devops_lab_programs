# Program - 2
## Develop a Multi-Stage Dockerfile for Container Orchestration

### Course
DevOps Automation (MCA2621A)

### Objective
Develop a multi-stage Dockerfile to optimize image size, improve security, and streamline the build and deployment process.

### Project Structure
```text
Program-2/
├── Dockerfile
├── package.json
├── package-lock.json
├── src/
│   └── index.js
└── README.md

1. Navigate to Program-2 & Create src/ Directory
Bash

cd ~/Documents/3rd\ sem/Devops/devops_lab_programs
mkdir -p Program-2/src
cd Program-2

2. Initialize package.json & Install Express
Bash

# Initialize package.json
npm init -y

# Install Express (this also generates package-lock.json)
npm install express

Now update package.json to include the build script (which copies src/index.js into dist/index.js so RUN npm run build works in the Dockerfile):
Bash

cat << 'EOF' > package.json
{
  "name": "program-2",
  "version": "1.0.0",
  "description": "Multi-stage Dockerfile for Node.js Express app",
  "main": "dist/index.js",
  "scripts": {
    "build": "mkdir -p dist && cp src/index.js dist/index.js",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "express": "^5.1.0"
  }
}
EOF

(Or simply open nano package.json and add "build": "mkdir -p dist && cp src/index.js dist/index.js" under "scripts", leaving your installed express version as-is.)
3. Create src/index.js
Bash

cat << 'EOF' > src/index.js
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.send('Hello from multi-stage Docker!');
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
EOF

4. Create Dockerfile (Multi-Stage)
Bash

cat << 'EOF' > Dockerfile
# Stage 1: Build Stage
FROM node:20-alpine AS builder

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package.json package-lock.json ./
RUN npm install

# Copy application source code
COPY . .

# Build the application
RUN npm run build

# Stage 2: Production Stage
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy only necessary files from build stage
COPY --from=builder /app/package.json ./
COPY --from=builder /app/package-lock.json ./
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

# Expose the application port
EXPOSE 3000

# Start the application
CMD ["node", "dist/index.js"]
EOF

Verify your folder structure:
Bash

ls -la && ls -la src/

5. Build & Verify the Multi-Stage Image
Bash

docker build -t program-2 .
docker images program-2

6. Run the Container & Test the App
Bash

docker run -d -p 3000:3000 --name node-container program-2
docker ps
curl http://localhost:3000

Expected Output:
Plaintext

Hello from multi-stage Docker!

(You can also open http://localhost:3000 in your browser.)
7. Clean-Up (After Verifying)
Bash

docker container stop node-container
docker container rm node-container
docker image rm program-2

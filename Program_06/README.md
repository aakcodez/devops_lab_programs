# Program - 6
## Deploy an Automated Build Pipeline using Docker Hub & GHCR

### Course
DevOps Automation (MCA2621A)

### Description
The problem statement aims to deploy an automated build pipeline using Docker Hub and GitHub Container Registry (GHCR) for continuous image building and distribution. This ensures that every code push in the repository can be built into updated container images and stored in remote registries.

### Prerequisites
- A **Docker Hub Account**: https://hub.docker.com/ (Username: `anvitaak01`)
- A **GitHub Account**: https://github.com/ (Username: `aakcodez`)
- **Docker Engine** and **Git** installed locally

### Project Structure
```text
Program_06/
├── Dockerfile
├── index.js
├── package.json
├── package-lock.json
└── README.md

Step-by-Step Execution Guide
Step 1: Generate Personal Access Tokens (PAT)
1a. GitHub Personal Access Token (for GHCR)

    Navigate to Settings → Developer Settings → Personal Access Tokens → Tokens (classic) (or Fine-grained Tokens).

    Generate a new token with the following scopes:

        write:packages

        read:packages

    Copy and store this token securely (it will not be shown again).

1b. Docker Hub Personal Access Token (for Docker Hub CLI)

    Log in to Docker Hub.

    Click your profile icon (top right) → Account Settings → Personal access tokens.

    Click Generate new token, give it a name (e.g., devops-lab), and select Read & Write permissions.

    Click Generate and copy the token immediately.

Step 2: Create Application Files & Build the Image

Create index.js:
JavaScript

// index.js
const express = require("express");
const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
  res.send("Hello from Program 6 Docker Registry Pipeline!");
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

Create Dockerfile with comments:
Dockerfile

# Use official Node.js lightweight alpine image
FROM node:18-alpine

# Set working directory inside container
WORKDIR /app

# Copy dependency manifest files
COPY package*.json ./

# Install application dependencies
RUN npm install

# Copy application source code
COPY . .

# Expose server port
EXPOSE 3000

# Specify default execution command
CMD ["node", "index.js"]

Build the local image:
Bash

docker build -t program-6 .

Step 3: Tag the Image for Docker Hub
Bash

docker tag program-6 anvitaak01/program-6:latest

Step 4: Push the Image to Docker Hub

Log into Docker Hub using your Docker Hub PAT and push the tagged image:
Bash

# Log in using Docker Hub PAT
echo "<DOCKER_HUB_PAT>" | docker login -u anvitaak01 --password-stdin

# Push image to Docker Hub
docker push anvitaak01/program-6:latest

Step 5: Tag the Image for GitHub Container Registry (GHCR)
Bash

docker tag program-6 ghcr.io/aakcodez/program-6:latest

Step 6: Push the Image to GHCR

Log in to GHCR using your GitHub PAT and push the image:
Bash

# Log in to GHCR
echo "<GITHUB_PAT>" | docker login ghcr.io -u aakcodez --password-stdin

# Push the image to GHCR
docker push ghcr.io/aakcodez/program-6:latest

Step 7: Connect the Local Project to GitHub

Add the remote repository (if not already linked):
Bash

git remote add origin [https://github.com/aakcodez/devops_lab_programs.git](https://github.com/aakcodez/devops_lab_programs.git)

If the remote exists but is incorrect, reset it:
Bash

git remote set-url origin [https://github.com/aakcodez/devops_lab_programs.git](https://github.com/aakcodez/devops_lab_programs.git)

Verify configuration:
Bash

git remote -v

Step 8: Push the Source Code to GitHub
Bash

git add Program_06/
git commit -m "feat: complete Program-6 deployment to Docker Hub and GHCR"
git push -u origin main

Step 9: Verify Uploads on Both Registries

    GitHub: Ensure devops_lab_programs contains Program_06, and navigate to Packages under your profile (https://github.com/aakcodez?tab=packages) to verify ghcr.io/aakcodez/program-6:latest is visible.

    Docker Hub: Check under Repositories (https://hub.docker.com/repositories) that anvitaak01/program-6:latest is listed.

Step 10: Clean-Up (Optional)
Bash

docker rmi program-6 anvitaak01/program-6:latest ghcr.io/aakcodez/program-6:latest

Expected Outcomes

    Establish a link between the source code repository and container registries (Docker Hub & GHCR).

    Build, tag, and push Docker images securely using Personal Access Tokens (PATs).

    Verify that updated images are available on Docker Hub and GHCR for deployment.

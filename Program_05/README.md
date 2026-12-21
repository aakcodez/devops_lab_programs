---

### Command to Generate this `README.md` directly in Terminal

Run this inside your `Program_05` folder to write the entire file in one step:

```bash
cat << 'EOF' > README.md
# Program 5 – Demonstrate CI Integration by Running Jenkins in a Docker Container

## Description
The problem statement focuses on demonstrating Continuous Integration (CI) by deploying and running Jenkins inside a Docker container. This setup showcases how Docker simplifies Jenkins installation and enables automated build and integration workflows.

## Software Requirements
- Docker Engine
- Docker Compose (https://docs.docker.com/compose/install/)

Verify installation:
docker --version
docker compose version

## Project Structure
Program_05/
├── Dockerfile
├── docker-compose.yml
├── .gitignore
└── README.md

1. Navigate to Program_05
Bash

cd ~/Documents/3rd\ sem/Devops/devops_lab_programs/Program_05

2. Create Commented Dockerfile
Bash

cat << 'EOF' > Dockerfile
# Use the official Jenkins Long-Term Support (LTS) base image
FROM jenkins/jenkins:lts

# Switch to root user to install system packages
USER root

# Update package index and install Docker CLI so Jenkins can interact with Docker
RUN apt-get update && apt-get install -y docker.io

# Switch back to the non-root jenkins user for security
USER jenkins
EOF

3. Create Commented docker-compose.yml

(Note: The obsolete version: '3.8' line is removed so Docker Compose v2 doesn't print a warning.)
Bash

cat << 'EOF' > docker-compose.yml
services:
  jenkins:
    # Build the image from the Dockerfile in the current directory
    build: .
    # Name the running container
    container_name: jenkins-ci
    # Map host ports to Jenkins web UI (8080) and agent port (50000)
    ports:
      - "8080:8080"
      - "50000:50000"
    # Persist Jenkins data and share the host Docker socket
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock

# Define the named volume for persistent Jenkins configuration
volumes:
  jenkins_home:
EOF

4. Build & Start Jenkins
Bash

docker compose up -d --build

Verify the container is running:
Bash

docker ps

5. Access Jenkins & Retrieve Initial Admin Password

    Open http://localhost:8080 in your browser.

    Run this command to get the unlock password:

Bash

docker exec jenkins-ci cat /var/jenkins_home/secrets/initialAdminPassword

    Paste that password into the Jenkins setup screen.

6. Clean-Up (Once Verified)
Bash

# Stop and remove the container and network (add -v to also remove the jenkins_home volume)
docker compose down

# List and remove the built image
docker images
docker image rm program_05-jenkins:latest

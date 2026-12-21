# Program - 1
## Build a Docker Container from a Custom Dockerfile

### Course
DevOps Automation (MCA2621A)

### Objective
Build a Docker container from a custom `Dockerfile` that packages a Flask application and its dependencies to run consistently across environments.

### Project Structure
```text
Program-1/
├── Dockerfile
├── app.py
├── requirements.txt
└── README.md

Files Overview

    Dockerfile — Build instructions for the container image

    app.py — Flask web app that returns "Hello, Docker!"

    requirements.txt — Python dependencies (flask)


1. Navigate to Program-1 Directory
Bash

cd ~/Documents/3rd\ sem/Devops/devops_lab_programs
mkdir -p Program-1
cd Program-1

2. Create app.py
Bash

cat << 'EOF' > app.py
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF

3. Create requirements.txt
Bash

cat << 'EOF' > requirements.txt
flask
EOF

4. Create Dockerfile
Bash

cat << 'EOF' > Dockerfile
# Use an official lightweight Python image
FROM python:3.12-slim

# Set the working directory inside the container
WORKDIR /app

# Copy the requirements file first to leverage Docker caching
COPY requirements.txt .

# Install the dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code into the container
COPY . .

# Environment setting for the application
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0
ENV FLASK_RUN_PORT=5000

# Expose the port the app runs on
EXPOSE 5000

# Command to run the application
CMD ["flask", "run"]
EOF

Verify all three files are in place:
Bash

ls -la

5. Build the Docker Image
Bash

docker build -t program-1 .

Verify the image was created:
Bash

docker images program-1

6. Run the Docker Container
Bash

docker run -d -p 5000:5000 --name flask-container program-1

Verify the container is running:
Bash

docker ps

7. Test the Application

Check via terminal:
Bash

curl http://localhost:5000

Expected Output:
Plaintext

Hello, Docker!

You can also open http://localhost:5000 in your browser to see Hello, Docker!.
8. Clean-Up (Once Verified)
Bash

docker container stop flask-container
docker container rm flask-container
docker image rm program-1



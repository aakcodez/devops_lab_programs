# Program - 3 (Python Flask)
## Code a Dockerized Python Flask Application

### Course
DevOps Automation (MCA2621A)

### Objective
Build and run a Dockerized Python Flask web application by packaging the application code and its dependencies into a lightweight container image using a custom `Dockerfile`.

### Project Structure
```text
Program-3/
├── Dockerfile
├── app.py
├── requirements.txt
└── README.md


Step-by-Step Setup & Code
Step 1: Create Project Directory & Dependencies (requirements.txt)
Bash

mkdir -p Program-3
cd Program-3
echo "flask" > requirements.txt

Step 2: Create Application Code (app.py)
Python

from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello from Dockerized Flask App (Program 3)!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)

Step 3: Create Dockerfile
Dockerfile

# Use the official lightweight Python 3.12 slim image
FROM python:3.12-slim

# Set the working directory inside the container
WORKDIR /app

# Copy requirements.txt first to leverage Docker layer caching
COPY requirements.txt .

# Install Python dependencies without saving cache to keep the image smaller
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the Flask application code into the container
COPY . .

# Set Flask environment variables so it binds to all network interfaces
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0
ENV FLASK_RUN_PORT=5000

# Document the port the Flask application listens on
EXPOSE 5000

# Default command to start the Flask server when the container launches
CMD ["flask", "run"]

Execution Commands
Step 4: Build the Docker Image
Bash

docker build -t program-3-flask .

Step 5: Run the Container
Bash

docker run -d -p 5000:5000 --name flask-p3-container program-3-flask

Step 6: Verify & Test the Application
Bash

docker ps
curl http://localhost:5000

Or open http://localhost:5000 in your browser.
Step 7: Clean-Up Process
Bash

docker stop flask-p3-container
docker rm flask-p3-container
docker rmi program-3-flask



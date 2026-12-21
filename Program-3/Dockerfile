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


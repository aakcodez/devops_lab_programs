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

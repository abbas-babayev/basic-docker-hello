# Basic Docker Project

A simple Docker image that greets the user. Built on Alpine Linux.

## How to use

1. **Build the image:**
   ```bash
   docker build -t hello-captain .
   ```

2. **Run the container:**
   ```bash
   docker run hello-captain
   ```

## Advanced Version
The Dockerfile includes an ENV variable `NAME` that can be modified to change the greeting.


Url of the project: https://roadmap.sh/projects/basic-dockerfile

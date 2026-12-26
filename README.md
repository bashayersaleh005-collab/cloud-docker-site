# Cloud Lab — Docker Hosting
Run these commands from the directory containing Dockerfile:
```cmd
docker build -t cloud-lab .
docker run -d --name cloud-lab-container -p 8080:80 cloud-lab
docker ps
```
Open http://localhost:8080 and capture the build and running container evidence.
The container exposes port 80; the local host port is 8080.

# DevOps Workshop

## Life cycle

- Source code - VS Code
- Remote Repo - Git, GitHub
- Pipeline - Jenkins
- Container - Docker
- Test and Deploy - Kubernetes
- Platform - Cloud (AWS, Azure, GCP etc)


## Environment Setup

### *NPM*

```bash
npm init
npm install express dotenv
npm install nodemon --save-dev
```

### *Docker Image Creation*

```bash
docker build 'source dir with Dockerfile' -t 'path-to-image':'image tag'
```

### *Docker Image Verification*

```bash
docker ps
docker logs 'container-id'
docker exec -it 'container-id' /bin/sh
node server.js
apk add curl
ls
ls -ltr
curl -i localhost:3000
```

### *Docker Image Deploying*

```bash
docker ps
kubectl create deployment 'app-name' --image='container-id'
kubectl run nginx --image 'container-id'
```

## Notes

- Containers - Processing unit creation
- Images - Multiple files into a single encryption method
- Volumes - Database purpose
- Kubernetes - Test, build and deploy
- Create Dockerfile, .dockerignore, .gitignore
- Bind port number while creating a container if needed

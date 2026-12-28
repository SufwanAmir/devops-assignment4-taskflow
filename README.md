# TaskFlow - DevOps Assignment 4

A small Flask task manager backed by MySQL 8.0, deployed on a two-node K3s cluster.

- `RESPONSE_DELAY` - seconds the home page waits before responding (normally `0`)
- `Dockerfile` - web server image, pushed to `sufwanamir/devops-assignment4-taskflow`
- `k8s/` - Deployment and Service pairs, database PVC and web HPA
- `Jenkinsfile` - on every push to `main`: build, push to Docker Hub, roll out on K3s

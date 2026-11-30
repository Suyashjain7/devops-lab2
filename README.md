# DevOps Lab 2 – Docker and Kubernetes

Practical work focused on containerization, Kubernetes deployment, service exposure, scaling, rolling updates and rollback.

## Work covered

- Deploying an Nginx application on Kubernetes.
- Exposing the application through a NodePort service.
- Scaling a Deployment to three replicas.
- Updating the container image and checking rollout completion.
- Rolling back a Kubernetes Deployment using rollout undo.
- Building a custom Docker image for an Nginx-based application.
- Running containers with host-to-container port mapping.
- Inspecting container images and container lifecycle operations.
- Creating, stopping, restarting and removing a disposable container.

## Technology stack

Docker · Docker Desktop · Kubernetes · kubectl · Minikube · Nginx

## Practical evidence

The practical work includes Kubernetes manifests and command-line evidence for a Ready Minikube node, running application pods, a NodePort service, three Deployment replicas, an image update, a successful rollout and rollback.

The Docker practical includes the custom image `suyash-devops-lab2:1.0`, the application container `suyash-devops-container` and port mapping `8081:80`. A disposable container was also used to demonstrate create, stop, start and remove operations.

## Repository structure

Practical folders contain the corresponding Dockerfiles, Kubernetes YAML manifests, application files, command outputs and screenshots created during the lab work.

## Running the Kubernetes practical

Start Docker Desktop and Minikube, then inspect the manifests in the relevant practical folder before applying them:

```bash
kubectl apply -f <manifest-file>.yaml
kubectl get deployments
kubectl get pods
kubectl get services
```

Check rollout status after an image update:

```bash
kubectl rollout status deployment/<deployment-name>
```

Rollback a Deployment when required:

```bash
kubectl rollout undo deployment/<deployment-name>
```

## Running the Docker practical

Build and run from the directory containing the Dockerfile:

```bash
docker build -t suyash-devops-lab2:1.0 .
docker run -d --name suyash-devops-container -p 8081:80 suyash-devops-lab2:1.0
docker ps
```

Open `http://localhost:8081` to view the application.

## Author

**Suyash Jain**  
B.Tech – Computer Science and Engineering

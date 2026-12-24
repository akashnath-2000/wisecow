
# Wisecow – Automated CI/CD and Kubernetes Deployment

## Project Overview

This project demonstrates the containerization, Kubernetes deployment, secure HTTPS access, and automated CI/CD implementation of the Wisecow application.

The application generates random fortune messages using Fortune and Cowsay. It is deployed on a local Kubernetes cluster using Minikube, with GitHub Actions for Continuous Integration and Argo CD for Continuous Deployment.

## Tools and Technologies

- Git and GitHub
- Docker and Docker Hub
- Kubernetes
- Minikube
- GitHub Actions
- Argo CD
- NGINX Ingress Controller
- OpenSSL
- TLS/HTTPS
- Bash Scripting
- Visual Studio Code

## CI/CD Architecture

Developer → GitHub → GitHub Actions → Docker Hub
→ Kubernetes Manifest Update → Argo CD
→ Kubernetes Deployment → Ingress → HTTPS

## Project Structure

    wisecow/
    ├── .github/
    │   └── workflows/
    │       └── cicd.yaml
    ├── .gitattributes
    ├── .gitignore
    ├── Dockerfile
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── wisecow.sh
    ├── LICENSE
    └── README.md

## 1. Clone the Repository

    git clone https://github.com/akashnath-2000/wisecow.git
    cd wisecow

## 2. Docker Containerization

Build the Docker image:

    docker build -t wisecow:v1 .

Run the container:

    docker run -d -p 4499:4499 --name wisecow wisecow:v1

Access the application:

    http://localhost:4499

## 3. Docker Hub

Docker Hub repository:

https://hub.docker.com/r/akash694/wisecow

Pull the Docker image:

    docker pull akash694/wisecow:v1

GitHub Actions automatically publishes additional images using commit SHA tags.

## 4. Kubernetes Deployment

Start Minikube:

    minikube start --driver=docker

Verify the cluster:

    kubectl get nodes

Deploy the application:

    kubectl apply -f deployment.yaml

Create the Kubernetes Service:

    kubectl apply -f service.yaml

Verify the resources:

    kubectl get deployments
    kubectl get pods
    kubectl get svc

Access the application:

    minikube service wisecow-service

The deployment maintains two application replicas.

## 5. TLS and HTTPS Configuration

Enable the NGINX Ingress Controller:

    minikube addons enable ingress

Generate a self-signed TLS certificate:

    openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
      -keyout tls.key -out tls.crt \
      -subj "/CN=wisecow.local" \
      -addext "subjectAltName=DNS:wisecow.local"

For Git Bash on Windows, prefix the OpenSSL command with MSYS_NO_PATHCONV=1.

Create the Kubernetes TLS Secret:

    kubectl create secret tls wisecow-tls \
      --cert=tls.crt --key=tls.key

Apply the Ingress configuration:

    kubectl apply -f ingress.yaml

Start the Minikube tunnel:

    minikube tunnel

Add the following entry to the Windows hosts file:

    127.0.0.1 wisecow.local

Access the application:

    https://wisecow.local

Verify HTTPS:

    curl.exe -k https://wisecow.local

The self-signed certificate is intended for local testing.

## 6. GitHub Actions – Continuous Integration

The GitHub Actions workflow automatically:

1. Checks out the source code.
2. Authenticates with Docker Hub.
3. Builds the Docker image.
4. Tags the image using the Git commit SHA.
5. Pushes the image to Docker Hub.
6. Updates the Kubernetes deployment manifest.
7. Commits the updated manifest to GitHub.

Required GitHub repository secrets:

- DOCKERHUB_USERNAME
- DOCKERHUB_TOKEN

The workflow requires repository contents write permission.

## 7. Argo CD – Continuous Deployment

Install Argo CD:

    kubectl create namespace argocd

    kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

Verify Argo CD:

    kubectl get pods -n argocd

Access the Argo CD dashboard:

    kubectl port-forward svc/argocd-server -n argocd 8080:443

Dashboard URL:

    https://localhost:8080

Retrieve the initial administrator password using Git Bash:

    kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d

Username: admin

Application configuration:

- Application Name: wisecow
- Project: default
- Repository: https://github.com/akashnath-2000/wisecow.git
- Target Revision: main
- Path: .
- Destination: https://kubernetes.default.svc
- Namespace: default
- Auto-Sync: Enabled
- Self Heal: Enabled
- Automatic Pruning: Disabled

Argo CD monitors the GitHub repository and automatically synchronizes updated Kubernetes manifests.

## 8. Deployment Verification

Verify the running pods:

    kubectl get pods

Verify the deployed image:

    kubectl get deployment wisecow-deployment -o jsonpath="{.spec.template.spec.containers[0].image}"

Verify the rolling update:

    kubectl rollout status deployment/wisecow-deployment

Verify Argo CD synchronization:

    kubectl get application wisecow -n argocd

## 9. Security Implementation

- Docker Hub credentials stored in GitHub Secrets.
- TLS encryption configured through Kubernetes Ingress.
- TLS private key excluded from Git version control.
- Commit-specific Docker image tags.
- GitOps-based deployment without exposing a local self-hosted runner.

## 10. Results

- Successful Docker containerization.
- Successful automated Docker image build and push.
- Two Kubernetes application replicas running.
- Successful GitOps synchronization.
- Successful automated Kubernetes rolling update.
- HTTPS access verified.

## Limitations

- Minikube is a local development environment.
- TLS certificates are self-signed.
- Continuous deployment requires the local Kubernetes cluster to remain operational.
- Production deployment would require additional security, monitoring, and infrastructure configuration.

## Conclusion

This project demonstrates an end-to-end DevOps CI/CD pipeline using Docker, Kubernetes, GitHub Actions, Argo CD, and TLS. The GitOps approach enables automated application deployment whenever the Kubernetes deployment manifest is updated.

## Credits

Original Wisecow application:
https://github.com/nyrahul/wisecow

## Author

Akash Kumar Nath

GitHub: https://github.com/akashnath-2000

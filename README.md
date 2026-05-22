# Kubernetes Demo Application

A simple Node.js web application for learning Kubernetes deployment.

## Application Features

- Simple REST API with endpoints:
  - `/` - Returns hello message with timestamp and pod name
  - `/health` - Health check endpoint
- Runs on port 3000
- Includes health and readiness probes

## Prerequisites

- Docker installed
- kubectl installed
- Node.js (for local development)
- Helm installed (for Helm deployment)
- GitHub account (for CI/CD)

## Free Kubernetes Options

### Local (Free)
1. **Minikube** - Local Kubernetes cluster
   ```bash
   # Install: https://minikube.sigs.k8s.io/docs/start/
   minikube start
   ```

2. **Kind** - Kubernetes in Docker
   ```bash
   # Install: https://kind.sigs.k8s.io/docs/user/quick-start/
   kind create cluster
   ```

3. **Docker Desktop** - Includes Kubernetes
   - Enable Kubernetes in Docker Desktop settings

### Cloud Free Tiers
1. **Google Kubernetes Engine (GKE)**
   - Free tier: $300 credit for new accounts
   - Autopilot mode with free e2-micro instances

2. **Oracle Cloud Free Tier**
   - Always Free: 4 OCPU and 24 GB memory for Kubernetes

3. **Azure Kubernetes Service (AKS)**
   - Free tier: $200 credit for new accounts

## Deployment Steps

### 1. Build Docker Image

```bash
# Build the image
docker build -t kubernetes-demo:latest .

# If using Minikube, load image into cluster
minikube image load kubernetes-demo:latest

# If using Kind, load image into cluster
kind load docker-image kubernetes-demo:latest --name kind
```

### 2. Deploy to Kubernetes

```bash
# Apply deployment
kubectl apply -f deployment.yaml

# Apply service
kubectl apply -f service.yaml
```

### 3. Verify Deployment

```bash
# Check pods
kubectl get pods

# Check services
kubectl get services

# View logs
kubectl logs -l app=kubernetes-demo
```

### 4. Access the Application

**For Minikube:**
```bash
minikube service kubernetes-demo-service
```

**For Kind:**
```bash
kubectl port-forward service/kubernetes-demo-service 8080:80
# Access at http://localhost:8080
```

**For Docker Desktop:**
```bash
kubectl port-forward service/kubernetes-demo-service 8080:80
# Access at http://localhost:8080
```

**For Cloud (LoadBalancer):**
```bash
# Get external IP
kubectl get service kubernetes-demo-service
# Wait for EXTERNAL-IP to be assigned, then access via that IP
```

## Test the Application

```bash
# Test root endpoint
curl http://localhost:8080

# Test health endpoint
curl http://localhost:8080/health
```

## Scaling

```bash
# Scale to 3 replicas
kubectl scale deployment kubernetes-demo --replicas=3
```

## Clean Up

```bash
# Delete deployment
kubectl delete -f deployment.yaml

# Delete service
kubectl delete -f service.yaml

# Delete Docker image
docker rmi kubernetes-demo:latest
```

## Troubleshooting

**Pods not starting:**
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

**Service not accessible:**
```bash
kubectl get endpoints
kubectl describe service kubernetes-demo-service
```

**Image pull errors:**
- Ensure image is loaded into the cluster (for local setups)
- For cloud, push image to a registry and update image name in deployment.yaml

## Helm Deployment

Helm charts provide a more flexible and maintainable way to deploy applications to Kubernetes.

### Install Helm

```bash
# On Linux/Mac
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# On Windows (using Chocolatey)
choco install kubernetes-helm

# Or download from: https://helm.sh/docs/intro/install/
```

### Deploy with Helm

```bash
# Build Docker image
docker build -t kubernetes-demo:latest .

# If using Minikube, load image
minikube image load kubernetes-demo:latest

# If using Kind, load image
kind load docker-image kubernetes-demo:latest --name kind

# Install/upgrade Helm chart
helm upgrade --install kubernetes-demo ./helm \
  --set image.repository=kubernetes-demo \
  --set image.tag=latest \
  --namespace default \
  --create-namespace

# Check deployment
helm status kubernetes-demo
kubectl get pods -l app.kubernetes.io/name=kubernetes-demo
```

### Customize with Values

```bash
# Deploy with custom values
helm upgrade --install kubernetes-demo ./helm \
  --set replicaCount=3 \
  --set resources.limits.cpu=500m \
  --set resources.limits.memory=512Mi \
  --namespace default

# Or use a custom values file
helm upgrade --install kubernetes-demo ./helm \
  -f custom-values.yaml \
  --namespace default
```

### Uninstall

```bash
helm uninstall kubernetes-demo -n default
```

## GitHub Actions CI/CD

Automated deployment pipeline that builds and deploys to Kubernetes when code is pushed to GitHub.

### Setup Requirements

1. **Create GitHub Repository**
   - Push this code to a GitHub repository
   - Enable GitHub Actions in repository settings

2. **Configure Kubernetes Secrets**
   - Get your kubeconfig file from your Kubernetes cluster
   - Encode it to base64:
     ```bash
     cat ~/.kube/config | base64 -w 0
     ```
   - Add as GitHub Secret:
     - Go to Repository Settings → Secrets and variables → Actions
     - Add new secret named `KUBE_CONFIG`
     - Paste the base64-encoded kubeconfig

3. **Enable GitHub Container Registry**
   - Go to repository Settings → Actions → General
   - Under "Workflow permissions", select "Read and write permissions"

### How It Works

When you push code to `main` or `master` branch:
1. GitHub Actions builds a Docker image
2. Pushes image to GitHub Container Registry (ghcr.io)
3. Deploys to Kubernetes using Helm
4. Uses the commit SHA as image tag for traceability

### Manual Trigger

```bash
# Push to main branch
git add .
git commit -m "Update application"
git push origin main

# Watch the deployment in GitHub Actions tab
```

### Check Deployment

```bash
# View recent pods
kubectl get pods -l app.kubernetes.io/name=kubernetes-demo -n default

# View deployment history
helm history kubernetes-demo -n default

# View logs
kubectl logs -l app.kubernetes.io/name=kubernetes-demo -n default --tail=50
```

### Rollback

```bash
# Rollback to previous release
helm rollback kubernetes-demo -n default

# Or rollback to specific revision
helm rollback kubernetes-demo 2 -n default
```

## File Ownership

### DevOps Team Maintains:
- `Dockerfile` - Container configuration
- `helm/` - Helm charts and templates
- `.github/workflows/deploy.yml` - CI/CD pipeline
- `deployment.yaml`, `service.yaml` - Legacy Kubernetes manifests (if used)
- `README.md` - Deployment documentation

### Development Team Maintains:
- `app.js` - Application code
- `package.json` - Dependencies and scripts

### Collaboration Points:
- When app needs new dependencies → DevOps updates Dockerfile
- When resource requirements change → DevOps updates Helm values
- When deployment strategy changes → DevOps updates GitHub Actions workflow

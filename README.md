# DevOps Practical — Flask App

This repository implements the supplied practical phases: Flask app and pytest, GitHub Actions CI, Docker image, Kubernetes manifests, pod self-healing demonstration, and Render deployment preparation.

## 1. Run locally

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:5000

## 2. Run tests

```bash
pytest
```

## 3. GitHub

Create a **public**, empty repository named `devops-practical` on GitHub, then run from this folder:

```bash
git init
git add .
git commit -m "Complete DevOps practical"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/devops-practical.git
git push -u origin main
```

Replace `YOUR-GITHUB-USERNAME` with your actual username. GitHub Actions runs tests after push.

## 4. Docker

```bash
docker build -t flask-app:v1 .
docker run --rm -p 5000:5000 flask-app:v1
```

## 5. Docker Hub

```bash
docker login
docker tag flask-app:v1 YOUR-DOCKERHUB-USERNAME/flask-app:v1
docker push YOUR-DOCKERHUB-USERNAME/flask-app:v1
```

Then replace `YOUR-DOCKERHUB-USERNAME` in `k8s/deployment.yaml` with your Docker Hub username.

## 6. Kubernetes / Minikube

```bash
minikube start --driver=docker
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods
minikube service flask-service
```

For the self-healing demonstration, copy a pod name from `kubectl get pods`, then run:

```bash
kubectl delete pod POD-NAME
kubectl get pods -w
```

Kubernetes should create a replacement pod to maintain two replicas.

## 7. Render continuous deployment

1. Push the code to your public GitHub repository.
2. In Render, create a new Web Service and connect the repository.
3. Select branch `main`. Choose Docker runtime if prompted.
4. Create the service and wait for the Live URL.
5. Change the response string in `app.py`, commit and push; Render should rebuild and deploy.

## Notes

- The app uses Render's `PORT` environment variable when available, and defaults to port 5000 locally.
- Replace GitHub and Docker Hub username placeholders before using the commands/manifests.
- Kubernetes, Docker Hub, and Render deployment require your own accounts/tools and were not executed from this package.

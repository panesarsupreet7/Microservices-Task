
# Kubernetes Microservices Deployment Using Minikube

## 1. Project Overview

This project demonstrates the deployment of a containerized Node.js microservices application on Kubernetes using Minikube.

The application consists of four independent microservices:

- User Service – Port 3000
- Product Service – Port 3001
- Order Service – Port 3002
- Gateway Service – Port 3003

Each microservice is deployed using Kubernetes Deployments and exposed internally through ClusterIP Services.

NGINX Ingress Controller is configured to implement path-based routing.

## 2. Application Architecture

| Microservice | Port | Kubernetes Service |
|---|---:|---|
| User Service | 3000 | user-service |
| Product Service | 3001 | product-service |
| Order Service | 3002 | order-service |
| Gateway Service | 3003 | gateway-service |

## 3. Technologies Used

- Docker
- Kubernetes
- Minikube
- kubectl
- Node.js
- YAML
- NGINX Ingress Controller
- Visual Studio Code

## 4. Project Structure

```text
Microservices-Task/
├── Microservices/
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── ingress/
│   └── ingress.yaml
├── screenshots/
└── README.md
```

## 5. Minikube Setup

Start Minikube:

```powershell
minikube start --driver=docker
```

Verify Minikube:

```powershell
minikube status
kubectl get nodes
```

### Screenshot 1 – Minikube Startup

![Minikube Startup](./screenshots/01-Minikube-start.png)

## 6. Docker Images

Four existing Docker images were reused for deployment.

| Service | Docker Image |
|---|---|
| User | microservices-user-service:latest |
| Product | microservices-product-service:latest |
| Order | microservices-order-service:latest |
| Gateway | microservices-gateway-service:latest |

Load images into Minikube:

```powershell
minikube image load microservices-user-service:latest
minikube image load microservices-product-service:latest
minikube image load microservices-order-service:latest
minikube image load microservices-gateway-service:latest
```

Verify:

```powershell
minikube image ls
```

### Screenshot 2 – Minikube Images Loaded

![Minikube Images Loaded](./screenshots/02-Minikube-images-load.png)

## 7. Kubernetes Deployments

Four Deployment manifests were created inside the `deployments/` directory.

Each Deployment includes:

- Container image reference
- Container ports
- Replicas
- Environment variables
- Resource requests and limits
- Liveness probes
- Readiness probes
- Labels and selectors

Validate Deployment manifests:

```powershell
kubectl apply --dry-run=client -f deployments/
```

### Screenshot 3 – Deployment Validation

![Deployment Validation](./screenshots/03-deployment-validation.png)

### Screenshot 4 – Successful Validation

![Successful Validation](./screenshots/04-successful-validation.png)

## 8. Kubernetes Services

Four Kubernetes Services were created using the ClusterIP service type.

| Service | Port | Target Port | Type |
|---|---:|---:|---|
| user-service | 3000 | 3000 | ClusterIP |
| product-service | 3001 | 3001 | ClusterIP |
| order-service | 3002 | 3002 | ClusterIP |
| gateway-service | 3003 | 3003 | ClusterIP |

Kubernetes DNS enables internal service discovery using service names.

Examples:

```text
http://user-service:3000
http://product-service:3001
http://order-service:3002
http://gateway-service:3003
```

Validate Service manifests:

```powershell
kubectl apply --dry-run=client -f services/
```

## 9. Deploy Application on Kubernetes

Apply Deployments:

```powershell
kubectl apply -f deployments/
```

Apply Services:

```powershell
kubectl apply -f services/
```

Verify Deployments:

```powershell
kubectl get deployments
```

Verify Services:

```powershell
kubectl get services
```

Verify Pods:

```powershell
kubectl get pods -o wide
```

All four application Pods should reach Running status and show 1/1 readiness.

### Screenshot 5 – Kubernetes Pod Status

![Kubernetes Pod Status](./screenshots/05-Pod-status.png)

## 10. Application Testing Using Port Forwarding

Expose the Gateway locally:

```powershell
kubectl port-forward service/gateway-service 3003:3003
```

Keep this terminal running.

Open another terminal and test the Gateway health endpoint:

```powershell
curl.exe http://localhost:3003/health
```

Test User API:

```powershell
curl.exe http://localhost:3003/api/users
```

Test Product API:

```powershell
curl.exe http://localhost:3003/api/products
```

Test Order API:

```powershell
curl.exe http://localhost:3003/api/orders
```

### Screenshot 6 – Gateway Port Forwarding

![Gateway Port Forwarding](./screenshots/06-Port-forward-gateway-reachable.png)

### Screenshot 7 – Successful API Responses

![Successful API Responses](./screenshots/07-successful-api-responses.png)

### Screenshot 8 – Gateway Testing

![Gateway Testing](./screenshots/08-Gateway-test.png)

## 11. NGINX Ingress Configuration (Bonus)

Enable Ingress:

```powershell
minikube addons enable ingress
```

Verify Ingress Controller:

```powershell
kubectl get pods -n ingress-nginx
```

### Ingress Routing Rules

| Request Path | Backend Service |
|---|---|
| /api/users | user-service:3000 |
| /api/products | product-service:3001 |
| /api/orders | order-service:3002 |
| / | gateway-service:3003 |

Apply Ingress:

```powershell
kubectl apply -f ingress/ingress.yaml
```

Verify:

```powershell
kubectl get ingress
```

### Access Ingress Using Port Forwarding

```powershell
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
```

Keep this terminal running.

### Test Ingress Routes

User Service:

```powershell
curl.exe -i -H "Host: microservices.local" http://127.0.0.1:8080/api/users
```

Product Service:

```powershell
curl.exe -i -H "Host: microservices.local" http://127.0.0.1:8080/api/products
```

Order Service:

```powershell
curl.exe -i -H "Host: microservices.local" http://127.0.0.1:8080/api/orders
```

Gateway Health:

```powershell
curl.exe -i -H "Host: microservices.local" http://127.0.0.1:8080/health
```

### Screenshot 9 – Ingress Routing

![Ingress Routing](./screenshots/09-ingress-routing.png)

## 12. Application Logs

View Gateway logs:

```powershell
kubectl logs deployment/gateway-service
```

View User Service logs:

```powershell
kubectl logs deployment/user-service
```

View Product Service logs:

```powershell
kubectl logs deployment/product-service
```

View Order Service logs:

```powershell
kubectl logs deployment/order-service
```

### Screenshot – Application Logs

![Application Logs](./screenshots/10-logs.png)

## 13. Service Testing Evidence

The application was tested using port forwarding and API requests to verify service accessibility and application responses.

### Screenshot – Service Testing

![Service Testing](./screenshots/11-service-testing.png)

## 14. Troubleshooting

Check Pod details:

```powershell
kubectl describe pod <pod-name>
```

Check application logs:

```powershell
kubectl logs deployment/gateway-service
```

Check Service endpoints:

```powershell
kubectl get endpoints
```

Check Ingress:

```powershell
kubectl get ingress
```

Check Ingress Controller logs:

```powershell
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

Check Minikube:

```powershell
minikube status
```

### Common Issues

| Issue | Solution |
|---|---|
| ImagePullBackOff | Verify image names and Minikube image availability |
| CrashLoopBackOff | Inspect application logs |
| Pod not ready | Check readiness probes and health endpoints |
| Service connection failure | Verify selectors, ports and endpoints |
| Ingress connection failure | Check Ingress Controller and port forwarding |
| HTTP 404 | Verify backend routes and rewrite configuration |
| Port forwarding stopped | Restart kubectl port-forward |

## 15. Final Verification

Run the following commands:

```powershell
minikube status
kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl get ingress
```

## 16. Conclusion

This project demonstrates the deployment of a containerized Node.js microservices application on Kubernetes using Minikube.

The implementation covers:

- Docker image management
- Kubernetes Deployments
- Resource requests and limits
- Liveness and readiness probes
- ClusterIP Services
- Kubernetes internal DNS and service discovery
- Application testing using port forwarding
- NGINX Ingress Controller
- Path-based routing and URL rewriting
- Application logs and troubleshooting

The project provides practical experience with Kubernetes orchestration, microservices deployment, service communication, Ingress configuration, and application troubleshooting.

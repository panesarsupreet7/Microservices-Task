
**# Dockerized Microservices Application**

A containerized Node.js microservices application built using Docker and Docker Compose. The project demonstrates microservices architecture, Docker image creation, container networking, API Gateway routing, health checks, and REST API testing.

**---**

**# Project Overview**

This project consists of four independent services: User Service, Product Service, Order Service, and Gateway Service.

Each service runs inside its own Docker container. Docker Compose builds and manages the containers and connects them through a shared Docker network. The Gateway provides a single entry point for accessing the User, Product, and Order services.

**---**

**# Architecture**

```text
                  +----------------------+
                  |   Client / Browser   |
                  |      PowerShell      |
                  +----------+-----------+
                             |
                             ▼
                  +----------------------+
                  |    Gateway Service   |
                  |       Port 3003       |
                  +----------+-----------+
                             |
              +--------------+--------------+
              |              |              |
              ▼              ▼              ▼
     +----------------+ +----------------+ +----------------+
     |  User Service  | | Product Service| |  Order Service |
     |   Port 3000    | |   Port 3001    | |   Port 3002    |
     +----------------+ +----------------+ +----------------+
              |              |              |
              +--------------+--------------+
                             |
                             ▼
                  +----------------------+
                  |   Docker Network     |
                  |  Service Discovery   |
                  +----------------------+
```

**---**

**# Technologies Used**

| Technology | Purpose |
|-------------|---------|
| Docker | Packages each service into a container |
| Docker Compose | Builds and manages all four services |
| Node.js | Runs the service applications |
| REST APIs | Enables communication through HTTP requests |
| Docker Networking | Allows containers to communicate |
| PowerShell | Tests health endpoints and APIs |
| Git and GitHub | Version control and repository hosting |

**---**

**# Repository Structure**

```text
Microservices-Task/
│
├── README.md
├── .gitignore
├── LICENSE
│
├── Microservices/
│   ├── gateway-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── user-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── product-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── order-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   └── docker-compose.yml
│
└── screenshots/
    ├── 1.Fork-application.png
    ├── 2.Clone-application.png
    ├── 3.Docker-compose-build.png
    ├── 4.Gateway-service-healthy.png
    ├── 5.User-service-healthy.png
    ├── 6.Order-service-healthy.png
    ├── 7.Product-service-healthy.png
    ├── 8.User-service-testing.png
    ├── 9.Products-service-testing.png
    ├── 10.Pushing-data-to-order.png
    ├── 11.Order-service-testing.png
    ├── 12.Gateway-service-users-testing.png
    ├── 13.Gateway-service-products-testing.png
    └── 14.Gateway-service-orders-testing.png
```

**---**

**# Prerequisites**

- Docker Desktop
- Git
- Visual Studio Code
- Basic knowledge of Docker and REST APIs
- Node.js knowledge for understanding the application code

Verify Docker and Docker Compose installation:

```powershell
docker --version
docker compose version
```

**---**

**# Project Workflow**

```text
Clone Repository from GitHub
            │
            ▼
Navigate to Microservices Directory
            │
            ▼
Build Docker Images
            │
            ▼
Start Four Containers
            │
            ▼
Verify Service Health
            │
            ▼
Test Individual Service APIs
            │
            ▼
Create an Order Through Gateway
            │
            ▼
Verify Gateway API Responses
```

**---**

**# Implementation Guide**

| Step | Description |
|------|-------------|
| 01 | Fork the repository |
| 02 | Clone the repository |
| 03 | Review the project structure |
| 04 | Create Docker images using Dockerfiles |
| 05 | Configure services using Docker Compose |
| 06 | Build and start the containers |
| 07 | Verify service health endpoints |
| 08 | Test User and Product services |
| 09 | Create and retrieve an order |
| 10 | Test Gateway endpoints |
| 11 | Review container status and logs |

**---**

**# 01. Fork the Repository**

Fork the original repository on GitHub to create your own copy. This allows you to work on the project and push changes to your own repository.

![Fork application](screenshots/1.Fork-application.png)

**---**

**# 02. Clone the Repository**

Clone your fork to your local machine.

```powershell
git clone <YOUR-FORK-URL>
cd Microservices-Task
```

![Clone application](screenshots/2.Clone-application.png)

**---**

**# 03. Dockerize the Services**

Each microservice has its own Dockerfile. The Dockerfile defines the base image, working directory, dependencies, application files, exposed port, and startup command.

Example Dockerfile for the User Service:

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

The services use the following ports:

| Service | Port |
|---------|------|
| User Service | 3000 |
| Product Service | 3001 |
| Order Service | 3002 |
| Gateway Service | 3003 |

**---**

**# 04. Build and Start the Containers**

Build the Docker images and start all services:

```powershell
docker compose up -d --build
```

Check the running containers:

```powershell
docker compose ps
```

![Docker Compose build](screenshots/3.Docker-compose-build.png)

**---**

**# 05. Verify Service Health**

Each service exposes a `/health` endpoint to verify that the application is responding.

| Service | Health Endpoint |
|---------|-----------------|
| Gateway Service | `http://localhost:3003/health` |
| User Service | `http://localhost:3000/health` |
| Order Service | `http://localhost:3002/health` |
| Product Service | `http://localhost:3001/health` |

Example PowerShell command:

```powershell
Invoke-RestMethod http://localhost:3003/health
```

**Gateway Service**

![Gateway Service health](screenshots/4.Gateway-service-healthy.png)

**User Service**

![User Service health](screenshots/5.User-service-healthy.png)

**Order Service**

![Order Service health](screenshots/6.Order-service-healthy.png)

**Product Service**

![Product Service health](screenshots/7.Product-service-healthy.png)

**---**

**# 06. Test the User Service**

The User Service provides user data through its `/users` endpoint.

```powershell
Invoke-RestMethod http://localhost:3000/users
```

![User Service testing](screenshots/8.User-service-testing.png)

**---**

**# 07. Test the Product Service**

The Product Service provides product data through its `/products` endpoint.

```powershell
Invoke-RestMethod http://localhost:3001/products
```

![Product Service testing](screenshots/9.Products-service-testing.png)

**---**

**# 08. Create an Order Through the Gateway**

The Gateway exposes a POST endpoint for creating orders. The following PowerShell example sends a user ID and product ID to the Gateway.

```powershell
$body = @{
    userId = 1
    productId = 1
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:3003/api/orders" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

The Gateway forwards the request to the Order Service, which processes the order and returns a response.

![Pushing data to order](screenshots/10.Pushing-data-to-order.png)

**---**

**# 09. Retrieve Orders**

Use the Gateway to retrieve the available orders:

```powershell
Invoke-RestMethod http://localhost:3003/api/orders
```

The response should include the order created in the previous step.

![Order Service testing](screenshots/11.Order-service-testing.png)

**Note:** Orders are stored in memory in the current implementation. They are not persisted to a database and may be lost when the Order Service restarts.

**---**

**# 10. Test Gateway — User API**

The Gateway provides a unified endpoint for retrieving user data.

```powershell
Invoke-RestMethod http://localhost:3003/api/users
```

![Gateway users testing](screenshots/12.Gateway-service-users-testing.png)

**---**

**# 11. Test Gateway — Product API**

Retrieve product data through the Gateway:

```powershell
Invoke-RestMethod http://localhost:3003/api/products
```

![Gateway products testing](screenshots/13.Gateway-service-products-testing.png)

**---**

**# 12. Test Gateway — Order API**

Retrieve order data through the Gateway:

```powershell
Invoke-RestMethod http://localhost:3003/api/orders
```

![Gateway orders testing](screenshots/14.Gateway-service-orders-testing.png)

**---**

**# Useful Docker Commands**

Check running containers:

```powershell
docker compose ps
```

View logs from all services:

```powershell
docker compose logs
```

View logs continuously:

```powershell
docker compose logs -f
```

Stop and remove the containers and Compose-created network:

```powershell
docker compose down
```

Rebuild and start the application:

```powershell
docker compose up -d --build
```

**---**

**# Testing**

The application can be validated by:

- Building the Docker images successfully.
- Starting all four services using Docker Compose.
- Checking the health endpoints of each service.
- Retrieving users from the User Service.
- Retrieving products from the Product Service.
- Creating an order through the Gateway.
- Retrieving orders through the Gateway.
- Reviewing container status and logs.

**---**

**# Key Learnings**

- Docker image creation using Dockerfiles.
- Container management using Docker Compose.
- Microservices architecture and service separation.
- Docker networking and service-name-based communication.
- REST API testing using PowerShell.
- API Gateway routing.
- Container health verification.
- Troubleshooting container startup and application issues.

**---**

**# Conclusion**

This project demonstrates how to package, deploy, and test a multi-service Node.js application using Docker and Docker Compose. It provides practical experience with containerization, service networking, API Gateway routing, health checks, and REST API validation.

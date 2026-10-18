Dockerized Microservices Application
1. Project Overview
This project demonstrates how to containerize a Node.js microservices application using Docker and Docker Compose. It contains four services:
- Gateway Service — a single entry point that routes API requests.
- User Service — returns user data.
- Product Service — returns product data.
- Order Service — creates and returns orders.
Docker Compose builds and runs the containers and connects them through a shared Docker network.
2. Architecture
                    Client / PowerShell
                            |
                            v
                    API Gateway :3003
                     /      |      \
                    v       v       v
             User Service  Product  Order Service
                :3000      Service     :3002
                            :3001
Service	Port	Purpose
Gateway Service	3003	Routes requests to the other services
User Service	3000	Returns user data
Product Service	3001	Returns product data
Order Service	3002	Creates and returns orders


3. Prerequisites
Install the following tools:
- Docker Desktop
- Git
- Visual Studio Code (recommended)
Verify Docker is installed and running:
docker --version
docker compose version
4. Fork the Repository
Fork the original project repository on GitHub to create your own copy. This allows you to make changes and push your work to your own GitHub repository.
Screenshot — Fork application

5. Clone the Repository
Clone your fork to your local computer and open the project in Visual Studio Code.
Example:
git clone <YOUR-FORK-URL>
cd Microservices-Task
Replace <YOUR-FORK-URL> with the URL of your own fork.
Screenshot — Fork application

![Fork Application](screenshots/1.Fork-application.png)

![Clone Application](screenshots/2.Clone-application.png)

6. Project Structure
The repository is organized as follows:
Microservices-Task/
├── Microservices/
│   ├── gateway-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   ├── order-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   ├── product-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   ├── user-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   └── docker-compose.yml
├── screenshots/
├── README.md
├── .gitignore
└── LICENSE
Each service has its own Dockerfile and Node.js application files. The docker-compose.yml file is inside the Microservices directory.
7. Dockerize the Services
Each service has a Dockerfile that uses a Node.js base image, sets the working directory, installs dependencies, copies the application files, exposes the appropriate port, and starts app.js.
Example Dockerfile for User Service:
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
The other Dockerfiles use the same general approach with their respective ports:
- User Service — 3000
- Product Service — 3001
- Order Service — 3002
- Gateway Service — 3003

8. Build and Start the Containers
docker compose up -d --build
Docker Compose builds the images and starts the four containers.
Screenshot — Docker Compose build



9. Verify Service Health
Each service exposes a /health endpoint. Use a browser or PowerShell to test each endpoint.
Service	Health endpoint
Gateway Service	http://localhost:3003/health
User Service	http://localhost:3000/health
Order Service	http://localhost:3002/health
Product Service	http://localhost:3001/health


Example:
Invoke-RestMethod http://localhost:3003/health
A successful response indicates that the endpoint is responding.
9.1 Gateway Service health

9.2 User Service health

9.3 Order Service health

9.4 Product Service health

10. Test the Individual Service APIs
The following tests verify that the services return data on their exposed ports.
10.1 Test User Service
Invoke-RestMethod http://localhost:3000/users
Screenshot — User Service testing

10.2 Test Product Service
Invoke-RestMethod http://localhost:3001/products
Screenshot — Product Service testing

11. Create an Order
The Order Service supports a POST /orders endpoint. In this project, an order can be created through the Gateway by sending a user ID and product ID.
Run the following PowerShell commands:
$body = @{
    userId = 1
    productId = 1
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:3003/api/orders" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
The request passes through the Gateway to the Order Service, which creates an order and returns the response.
Screenshot — Creating an order

12. Verify Orders
Retrieve the orders through the Gateway:
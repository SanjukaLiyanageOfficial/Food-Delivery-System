# Food Delivery System (Microservices Architecture)

A robust, enterprise-grade, microservices-based Food Delivery System built using **Node.js**, **Express**, **MongoDB**, **RabbitMQ**, and a modern **React (Vite)** frontend. The system employs the **API Gateway pattern** to route client traffic, handle cross-cutting concerns (authentication, rate limiting, logging), and maintain decoupled, self-contained business services.

---

## 🏗️ System Architecture Overview

The system architecture decouples different domains of the food delivery business into independent microservices. Below is a high-level visualization of the service interaction and flow:

```mermaid
graph TD
    Client[React Frontend / Clients] -->|HTTP/REST requests| Gateway[API Gateway :3000]
    
    %% API Routing
    Gateway -->|Proxy| UserSvc[User Service :3001]
    Gateway -->|Proxy| RestSvc[Restaurant Service :3003]
    Gateway -->|Proxy| OrderSvc[Order Service :3004]
    Gateway -->|Proxy| DelivSvc[Delivery & Tracking :3005]
    Gateway -->|Proxy| NotifSvc[Notification Service :3006]
    
    %% Database Relationships
    UserSvc --> Mongo[(MongoDB)]
    RestSvc --> Mongo
    OrderSvc --> Mongo
    DelivSvc --> Mongo
    NotifSvc --> Mongo
    
    %% Asynchronous Event Broker
    UserSvc -.->|Publish events| Broker((RabbitMQ))
    OrderSvc -.->|Publish events| Broker
    DelivSvc -.->|Publish events| Broker
    Broker -.->|Consume events| NotifSvc
```

---

## 🛠️ Detailed Service breakdown

### 1. API Gateway (Port `3000`)
The central gateway that processes all external client requests.
* **Routing & Proxying:** Routes calls to appropriate microservices based on paths.
* **Authentication & Authorization:** Validates JWT access tokens at the entrance.
* **Security & Reliability:** Integrated with `helmet` for HTTP headers security and global rate limiters (`express-rate-limit`) to prevent abuse.

### 2. User Service (Port `3001`)
Responsible for accounts, authentication, and permissions.
* **User Management:** Registration, login, profile retrieval, updates, and secure password changes.
* **Role-Based Access Control (RBAC):** Restricts access based on roles: `Customer`, `Restaurant Admin`, `Delivery Person`, and `System Admin`.
* **Event Publishing:** Publishes user lifecycle events (`user.registered`, `user.login`, `user.updated`) to RabbitMQ.

### 3. Restaurant Service (Port `3003`)
Manages restaurants and their catalogs.
* **Restaurants:** Handles restaurant metadata (name, address, owner details, status).
* **Menu Management:** Allows restaurant owners to create, update, delete menu items, and toggle item availability.

### 4. Order Service (Port `3004`)
Manages the ordering process.
* **Shopping Cart:** In-memory or database-backed shopping cart operations (add, edit quantities, clear items).
* **Order Lifecycle:** Creation of orders, processing state changes, and cancellation rules.
* **Event Publishing:** Publishes `order.created`, `order.updated`, and `order.cancelled` events to the message broker.

### 5. Delivery Service (Port `3005`)
Coordinates dispatching and tracking.
* **Driver Matching:** Finds active delivery personnel for assignable orders.
* **Tracking:** Tracks active deliveries through statuses (`assigned`, `picked_up`, `delivered`).
* **Real-time updates:** Direct synchronization with the order service to update delivery states.

### 6. Notification Service (Port `3006`)
Processes notifications asynchronously.
* **Email dispatch:** Integrates with an SMTP server (Brevo config preset) to send transactional emails.
* **Event Consumption:** Consumes events from RabbitMQ and triggers matching email templates (e.g. sending a registration welcome email, order receipt, or delivery status change alerts).

### 7. Frontend (Port `80` / Dev Port `5173`)
A React-based web app.
* **Visuals & UI:** Responsive layouts built with modern component architectures.
* **User Flows:** Customer browsing and ordering flow, restaurant manager dashboards, driver acceptance screens, and admin user controls.

---

## 🔌 Port Mapping Summary

| Service | Host Port | Docker Container Name | Description |
| :--- | :--- | :--- | :--- |
| **Frontend** | `80` | `frontend` | React Single Page Application (Nginx) |
| **API Gateway** | `3000` | `api-gateway` | Main gateway & routing middleware |
| **User Service** | `3001` | `user-service` | Identity provider & profiles service |
| **Restaurant Service**| `3003` | `restaurant-service` | Menu & restaurant management |
| **Order Service** | `3004` | `order-service` | Shopping carts & order states |
| **Delivery Service** | `3005` | `delivery-service` | Driver tracking & dispatching |
| **Notification Service**| `3006` | `notification-service` | Email sending & message templating |
| **MongoDB** | `27017`| `mongodb` | Common document store |
| **RabbitMQ Broker** | `5672` | `rabbitmq` | AMQP Message Broker Port |
| **RabbitMQ Management**| `15672`| `rabbitmq` | RabbitMQ Web Management UI |

---

## ⚡ How to Run the Application

### 🐳 Option A: Running with Docker (Recommended)

Make sure **Docker Desktop** is running on your machine.

#### On Windows:
1. Double-click or execute the helper batch script:
   ```cmd
   .\docker-commands.bat start
   ```

#### On macOS/Linux:
1. Make the helper script executable and run:
   ```bash
   chmod +x docker-commands.sh
   ./docker-commands.sh start
   ```

#### Direct Docker Compose Command:
Alternatively, you can run:
```bash
docker-compose up -d --build
```

#### Monitoring and Logs:
* View logs for all services: `docker-compose logs -f`
* View logs for a specific service: `docker-compose logs -f api-gateway`
* Check running containers: `docker-compose ps`

---

### 💻 Option B: Running Locally (Without Docker)

To run the application locally outside of Docker, you will need a running local instance of **MongoDB** (port `27017`) and **RabbitMQ** (port `5672`).

1. **Configure Environment Variables:**
   Copy `.env.example` in the root folder to `.env` (or configure `.env` files in each service directory):
   ```bash
   cp .env.example .env
   ```

2. **Install Dependencies:**
   Run `npm install` inside each service directory:
   ```bash
   # Root
   npm install
   
   # Services & Gateway
   cd api-gateway && npm install && cd ..
   cd user-service && npm install && cd ..
   cd restaurant-service && npm install && cd ..
   cd order-service && npm install && cd ..
   cd delivery-service && npm install && cd ..
   cd notification-service && npm install && cd ..
   cd frontend && npm install && cd ..
   ```

3. **Start the Services (in separate terminals):**
   ```bash
   # Start backend services
   cd user-service && npm run dev
   cd restaurant-service && npm run dev
   cd order-service && npm run dev
   cd delivery-service && npm run dev
   cd notification-service && npm run dev
   cd api-gateway && npm run dev
   
   # Start frontend application
   cd frontend && npm run dev
   ```

---

## 🧹 Cleaning Up & Resetting
To stop and remove all container configurations:
```bash
docker-compose down
```
To stop containers, delete volumes, and purge all MongoDB data:
```bash
docker-compose down -v
```
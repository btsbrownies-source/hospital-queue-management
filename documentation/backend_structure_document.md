# Backend Structure Document

This document outlines the backend architecture, database design, APIs, hosting setup, infrastructure, security, and maintenance strategy for the Hospital Queue Management System built with PHP and MySQL.

## 1. Backend Architecture

**Overall Design**
- Layered MVC (Model-View-Controller) structure:
  - **Models** handle database interactions.
  - **Controllers** process HTTP requests and responses.
  - **Services** encapsulate business logic (e.g., queue operations).
- **Design Patterns**:
  - **Repository Pattern** to abstract data access.
  - **Dependency Injection** for easier testing and flexibility.
  - **Middleware** for cross-cutting concerns (authentication, authorization, logging).

**Frameworks & Libraries**
- PHP 8+ with a modern framework (e.g., Laravel or Symfony).
- Composer for dependency management.

**Scalability & Performance**
- Clear separation of concerns allows parallel development and easier scaling of individual layers.
- Services and repositories can be distributed across multiple instances.
- Stateless HTTP layer supports horizontal scaling behind a load balancer.
- Caching layer (Redis) reduces database load for frequent reads.

## 2. Database Management

**Database Technology**
- Relational database: **MySQL** (version 8+).
- Migrations managed via the framework’s migration tool (e.g., Laravel Migrations).

**Data Practices**
- **Structured Schema** ensures data integrity and clear relationships.
- **Indexes** on foreign keys and frequently queried columns (e.g., `queue_id`, `doctor_id`).
- **Backups & Replication**:
  - Daily snapshots and binary logs for point-in-time recovery.
  - Master–slave (primary–replica) replication for read scaling and failover.
- **Transactions** for multi-step operations (calling next patient) to maintain consistency.

## 3. Database Schema

### Human-Readable Overview
- **patients**: Stores patient personal data.
- **doctors**: Stores doctor profiles.
- **rooms**: Tracks room identifiers and descriptions.
- **queues**: Defines different service lines (e.g., Cardiology, Cashier, Pharmacy).
- **doctor_room_assignments**: Links doctors to active rooms over time.
- **queue_entries**: Records each patient’s position and status in a queue.

### MySQL Schema Definition
```sql
CREATE TABLE patients (
  id INT AUTO_INCREMENT PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  date_of_birth DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE doctors (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(150) NOT NULL,
  department VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE rooms (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  location_description VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE queues (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  department_id INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE doctor_room_assignments (
  id INT AUTO_INCREMENT PRIMARY KEY,
  doctor_id INT NOT NULL,
  room_id INT NOT NULL,
  active_from DATETIME NOT NULL,
  active_to DATETIME,
  FOREIGN KEY (doctor_id) REFERENCES doctors(id),
  FOREIGN KEY (room_id) REFERENCES rooms(id)
);

CREATE TABLE queue_entries (
  id INT AUTO_INCREMENT PRIMARY KEY,
  patient_id INT NOT NULL,
  queue_id INT NOT NULL,
  status ENUM('waiting','called','completed') DEFAULT 'waiting',
  called_by_doctor_id INT,
  called_to_room_id INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (patient_id) REFERENCES patients(id),
  FOREIGN KEY (queue_id) REFERENCES queues(id),
  FOREIGN KEY (called_by_doctor_id) REFERENCES doctors(id),
  FOREIGN KEY (called_to_room_id) REFERENCES rooms(id)
);

-- Indexes for faster lookups
CREATE INDEX idx_queue_entries_queue_id ON queue_entries(queue_id);
CREATE INDEX idx_queue_entries_status ON queue_entries(status);
```  

## 4. API Design and Endpoints

**Architecture**: RESTful API over HTTPS, JSON payloads. All endpoints pass through authentication and authorization middleware.

**Key Endpoints**:
- **User Authentication**
  - POST `/api/auth/login` — log in and receive a token.
  - POST `/api/auth/logout` — invalidate the user session.
- **Queue Operations**
  - POST `/api/queues/{queueId}/join` — patient joins a queue.
  - POST `/api/queues/{queueId}/call-next` — doctor calls the next patient.
  - GET  `/api/queues/{queueId}` — list current queue entries and statuses.
- **Doctor–Room Assignment**
  - PUT `/api/doctors/{doctorId}/assign-room` — assign or move a doctor to a room.
  - GET `/api/doctors/{doctorId}/rooms` — view current and past room assignments.
- **Administration**
  - POST `/api/queues` — create a new service queue.
  - PUT `/api/queues/{queueId}` — update queue settings.
  - DELETE `/api/queues/{queueId}` — remove a queue.

**Communication Flow**:
1. Client sends authenticated request.
2. Middleware verifies JWT and user role.
3. Controller delegates to a Service (e.g., `QueueService`).
4. Service uses Repository to execute SQL within a transaction.
5. Real-time event is broadcast via WebSocket (or push service).
6. Controller returns JSON response.

## 5. Hosting Solutions

**Cloud Provider**: AWS (or equivalent such as GCP/Azure)
- **Compute**: EC2 Auto Scaling group or Elastic Beanstalk for PHP application.
- **Database**: Amazon RDS for MySQL in a Multi-AZ setup.
- **Storage**: S3 buckets for file uploads or logs.

**Benefits**
- High availability with automatic failover.
- Easy vertical/horizontal scaling.
- Pay-as-you-go cost model.

## 6. Infrastructure Components

- **Load Balancer** (AWS ELB) to distribute traffic across application instances.
- **Caching**:
  - Redis for session storage and caching frequent queries.
  - In-memory cache reduces database load.
- **Content Delivery Network** (CloudFront or Cloudflare) to serve static assets with low latency.
- **Real-Time Messaging**:
  - Pusher, Socket.IO, or self-hosted WebSocket server (Swoole/RoadRunner) to push queue updates instantly.

## 7. Security Measures

- **Authentication & Authorization**
  - JWT or Laravel Sanctum for token-based auth.
  - Role-Based Access Control (RBAC) stored in the database (`roles`, `permissions`).
- **Data Encryption**
  - TLS for all in-transit data.
  - AES encryption for sensitive fields at rest.
- **Input Validation**
  - Strict server-side validation on all endpoints.
  - Prepared statements or ORM to prevent SQL injection.
- **Environment Configuration**
  - `.env` file for credentials, never checked into version control.
- **Audit Logging**
  - Record critical actions (e.g., `call-next`, `assign-room`) with user and timestamp.

## 8. Monitoring and Maintenance

- **Performance Monitoring**
  - New Relic or Datadog to track response times and error rates.
  - CloudWatch (AWS) for CPU, memory, and disk I/O metrics.
- **Logging**
  - Centralized logs (ELK stack or CloudWatch Logs).
  - Log rotation and alerting on error spikes.
- **Maintenance Strategies**
  - Scheduled database backups and restores tested monthly.
  - Regular security patching of OS and PHP dependencies.
  - Automated migration runs during deployment pipelines.
  - Health checks and automated restarts for unhealthy instances.

## 9. Conclusion and Overall Backend Summary

This backend setup combines a proven, layered MVC architecture with strong security, real-time capabilities, and cloud-native hosting. It aligns with the hospital’s needs by:

- Ensuring **data integrity** through a well-defined MySQL schema and transactions.
- Enforcing **security** via RBAC, encrypted connections, and input validation.
- Delivering **scalability** and **high availability** with cloud autoscaling, load balancing, and managed services.
- Providing **real-time updates** so staff and patients always see the current queue status.

With clear separation of concerns, robust monitoring, and maintenance practices, this backend supports a reliable, maintainable, and performant hospital queue management system.
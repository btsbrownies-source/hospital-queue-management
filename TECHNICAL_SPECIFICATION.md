# Technical Specification: Advanced Hospital Queue Management System

## 1. Overview

### 1.1 Project Description
An advanced queue management system for hospitals that handles multiple queue types (doctor rooms, cashier, pharmacy), manages doctor room assignments, and provides real-time patient calling with room information.

### 1.2 Technology Stack
- **Backend**: PHP 8.2+ with Laravel 10.x framework
- **Database**: MySQL 8.0+
- **Frontend**: Blade templates with Tailwind CSS
- **Real-time Updates**: JavaScript with AJAX/WebSockets
- **Authentication**: Laravel Sanctum for API authentication

## 2. System Requirements

### 2.1 Functional Requirements

#### Core Features:
1. **Multi-Queue Support**
   - Doctor room queues (multiple doctors, multiple rooms)
   - Cashier queue
   - Pharmacy queue
   - Dynamic queue creation and management

2. **Doctor-Room Management**
   - Doctors can be assigned to different rooms
   - Real-time room assignment updates
   - Room transfer capabilities
   - Room availability tracking

3. **Patient Management**
   - Patient registration and information
   - Queue joining functionality
   - Ticket number generation
   - Queue status tracking

4. **Queue Operations**
   - Call next patient
   - Skip patient
   - Queue priority management
   - Wait time estimation

5. **Display Systems**
   - Staff dashboard with queue controls
   - Public display board showing current calls
   - Real-time updates
   - Room information display

### 2.2 Non-Functional Requirements

#### Performance:
- Handle 1000+ concurrent patients
- Response time < 2 seconds for queue operations
- Real-time updates with < 5 second latency

#### Security:
- Role-based access control (RBAC)
- Patient data protection
- Secure API endpoints
- Audit logging for all operations

#### Availability:
- 99.9% uptime
- Database backup and recovery
- Error handling and failover

## 3. Database Design

### 3.1 Entity Relationship Diagram

```mermaid
erDiagram
    PATIENTS ||--o{ QUEUE_ENTRIES : has
    DOCTORS ||--o{ QUEUE_ENTRIES : serves
    DOCTORS ||--o{ DOCTOR_ROOM_ASSIGNMENTS : assigned_to
    ROOMS ||--o{ DOCTOR_ROOM_ASSIGNMENTS : contains
    QUEUES ||--o{ QUEUE_ENTRIES : contains

    PATIENTS {
        int id PK
        string name
        string phone
        string email
        timestamp created_at
        timestamp updated_at
    }

    DOCTORS {
        int id PK
        string name
        string specialization
        string license_number
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    ROOMS {
        int id PK
        string name
        string floor
        string department
        string type
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    QUEUES {
        int id PK
        string name
        string type
        string status
        int prefix_number
        timestamp created_at
        timestamp updated_at
    }

    QUEUE_ENTRIES {
        int id PK
        int patient_id FK
        int queue_id FK
        int doctor_id FK
        string ticket_number
        string status
        timestamp called_at
        timestamp served_at
        timestamp created_at
        timestamp updated_at
    }

    DOCTOR_ROOM_ASSIGNMENTS {
        int id PK
        int doctor_id FK
        int room_id FK
        timestamp assigned_at
        timestamp expires_at
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
```

### 3.2 Table Structures

#### patients
```sql
CREATE TABLE patients (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    email VARCHAR(255),
    date_of_birth DATE,
    gender ENUM('male', 'female', 'other'),
    address TEXT,
    medical_record_number VARCHAR(50) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_name (name),
    INDEX idx_phone (phone),
    INDEX idx_medical_record (medical_record_number)
);
```

#### doctors
```sql
CREATE TABLE doctors (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    specialization VARCHAR(255),
    license_number VARCHAR(100) UNIQUE,
    email VARCHAR(255) UNIQUE,
    phone VARCHAR(20),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_name (name),
    INDEX idx_specialization (specialization),
    INDEX idx_active (is_active)
);
```

#### rooms
```sql
CREATE TABLE rooms (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    floor VARCHAR(20),
    department VARCHAR(100),
    type ENUM('consultation', 'examination', 'procedure', 'cashier', 'pharmacy') DEFAULT 'consultation',
    capacity INT DEFAULT 1,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_floor_department (floor, department),
    INDEX idx_type (type),
    INDEX idx_active (is_active)
);
```

#### queues
```sql
CREATE TABLE queues (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type ENUM('doctor', 'cashier', 'pharmacy', 'general') NOT NULL,
    status ENUM('active', 'inactive', 'paused') DEFAULT 'active',
    prefix VARCHAR(10) DEFAULT 'A',
    current_number INT DEFAULT 0,
    max_number INT DEFAULT 999,
    service_time_estimate INT DEFAULT 15,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_type_status (type, status),
    INDEX idx_active (status)
);
```

#### queue_entries
```sql
CREATE TABLE queue_entries (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    patient_id BIGINT UNSIGNED NOT NULL,
    queue_id BIGINT UNSIGNED NOT NULL,
    doctor_id BIGINT UNSIGNED NULL,
    ticket_number VARCHAR(20) NOT NULL,
    status ENUM('waiting', 'called', 'serving', 'served', 'skipped', 'cancelled') DEFAULT 'waiting',
    priority INT DEFAULT 0,
    called_at TIMESTAMP NULL,
    served_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (patient_id) REFERENCES patients(id) ON DELETE RESTRICT,
    FOREIGN KEY (queue_id) REFERENCES queues(id) ON DELETE CASCADE,
    FOREIGN KEY (doctor_id) REFERENCES doctors(id) ON DELETE SET NULL,
    INDEX idx_queue_status (queue_id, status),
    INDEX idx_ticket_number (ticket_number),
    INDEX idx_patient_queue (patient_id, queue_id),
    INDEX idx_doctor_status (doctor_id, status),
    INDEX idx_called_at (called_at),
    INDEX idx_priority (priority DESC, created_at ASC)
);
```

#### doctor_room_assignments
```sql
CREATE TABLE doctor_room_assignments (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    doctor_id BIGINT UNSIGNED NOT NULL,
    room_id BIGINT UNSIGNED NOT NULL,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (doctor_id) REFERENCES doctors(id) ON DELETE CASCADE,
    FOREIGN KEY (room_id) REFERENCES rooms(id) ON DELETE CASCADE,
    INDEX idx_doctor_active (doctor_id, is_active),
    INDEX idx_room_active (room_id, is_active),
    INDEX idx_assigned_at (assigned_at),
    UNIQUE KEY unique_doctor_active (doctor_id, is_active),
    UNIQUE KEY unique_room_active (room_id, is_active)
);
```

## 4. API Design

### 4.1 Authentication Endpoints

#### POST /api/auth/login
```json
{
  "email": "staff@hospital.com",
  "password": "password",
  "role": "staff"
}
```

#### POST /api/auth/logout
Headers: `Authorization: Bearer {token}`

### 4.2 Queue Management Endpoints

#### GET /api/queues
```json
{
  "data": [
    {
      "id": 1,
      "name": "Doctor Room A",
      "type": "doctor",
      "status": "active",
      "waiting_count": 5,
      "estimated_wait_time": 45
    }
  ]
}
```

#### POST /api/queues/{id}/join
```json
{
  "patient_id": 123,
  "priority": 0
}
```

Response:
```json
{
  "success": true,
  "ticket_number": "A-015",
  "estimated_wait_time": 30,
  "queue_position": 5
}
```

#### POST /api/queues/{id}/call-next
```json
{
  "doctor_id": 456
}
```

Response:
```json
{
  "success": true,
  "patient": {
    "id": 789,
    "name": "John Doe",
    "ticket_number": "A-015"
  },
  "room": {
    "id": 1,
    "name": "Room A-101",
    "floor": "1st Floor"
  }
}
```

#### GET /api/queues/{id}/status
```json
{
  "queue_info": {
    "id": 1,
    "name": "Doctor Room A",
    "type": "doctor"
  },
  "statistics": {
    "waiting_count": 8,
    "served_today": 25,
    "average_wait_time": 18,
    "estimated_wait_time": 35
  },
  "currently_serving": [
    {
      "ticket_number": "A-014",
      "patient_name": "Jane Smith",
      "room": "A-101",
      "doctor": "Dr. Johnson"
    }
  ]
}
```

### 4.3 Doctor-Room Assignment Endpoints

#### POST /api/doctors/{id}/assign-room
```json
{
  "room_id": 5
}
```

#### GET /api/doctors/{id}/current-room
```json
{
  "room": {
    "id": 5,
    "name": "Room B-205",
    "floor": "2nd Floor",
    "department": "Cardiology"
  },
  "assigned_at": "2024-01-15T09:00:00Z"
}
```

#### POST /api/doctors/{id}/transfer-room
```json
{
  "new_room_id": 7,
  "reason": "Equipment maintenance"
}
```

### 4.4 Patient Management Endpoints

#### POST /api/patients
```json
{
  "name": "John Doe",
  "phone": "+1234567890",
  "email": "john@example.com",
  "date_of_birth": "1980-05-15",
  "gender": "male",
  "address": "123 Main St"
}
```

#### GET /api/patients/search?q={query}
```json
{
  "data": [
    {
      "id": 123,
      "name": "John Doe",
      "phone": "+1234567890",
      "medical_record_number": "MRN-2024-0123"
    }
  ]
}
```

## 5. System Architecture

### 5.1 Backend Architecture (Laravel)

#### Service Layer Pattern:
```
Controllers
├── QueueController
├── DoctorController
├── PatientController
└── AssignmentController

Services
├── QueueManagementService
├── DoctorRoomAssignmentService
├── PatientService
└── NotificationService

Repositories
├── QueueRepository
├── DoctorRepository
├── PatientRepository
└── RoomRepository

Models
├── Patient
├── Doctor
├── Room
├── Queue
├── QueueEntry
└── DoctorRoomAssignment
```

#### Core Service Classes:

**QueueManagementService:**
```php
class QueueManagementService
{
    public function joinQueue(int $patientId, int $queueId, int $priority = 0): array
    public function callNextPatient(int $queueId, int $doctorId): array
    public function skipPatient(int $queueEntryId): bool
    public function getQueueStatus(int $queueId): array
    public function getQueueStatistics(int $queueId, string $date): array
}
```

**DoctorRoomAssignmentService:**
```php
class DoctorRoomAssignmentService
{
    public function assignDoctorToRoom(int $doctorId, int $roomId): DoctorRoomAssignment
    public function getCurrentRoom(int $doctorId): ?DoctorRoomAssignment
    public function transferDoctor(int $doctorId, int $newRoomId): bool
    public function getRoomOccupancy(): Collection
}
```

### 5.2 Frontend Architecture

#### Components Structure:
```
resources/views/
├── layouts/
│   └── app.blade.php
├── dashboard/
│   ├── index.blade.php (Staff Dashboard)
│   ├── queue-management.blade.php
│   └── room-assignment.blade.php
├── display/
│   └── public-board.blade.php (Public Display)
├── patients/
│   ├── index.blade.php
│   └── create.blade.php
└── components/
    ├── queue-card.blade.php
    ├── patient-ticket.blade.php
    └── room-display.blade.php
```

#### JavaScript Architecture:
```
public/js/
├── app.js (Main application)
├── queue-manager.js (Queue operations)
├── display-board.js (Public display updates)
├── room-assignment.js (Room management)
└── websocket-client.js (Real-time updates)
```

## 6. Real-time Features

### 6.1 WebSocket Integration
- Use Laravel WebSockets or Pusher
- Events: PatientCalled, QueueUpdated, RoomAssignmentChanged
- Channels:
  - `queue.{queue_id}` - Queue-specific updates
  - `display.all` - Public display updates
  - `staff.{role}` - Role-specific notifications

### 6.2 Event System
```php
// Events
PatientCalled::dispatch($queueEntry, $doctor, $room);
QueueUpdated::dispatch($queueId, $statistics);
RoomAssigned::dispatch($doctorId, $roomId);

// Listeners
UpdateDisplayBoard::class;
SendNotification::class;
LogActivity::class;
```

## 7. Security Considerations

### 7.1 Authentication & Authorization
- JWT tokens for API authentication
- Role-based access control:
  - **Admin**: Full system access
  - **Doctor**: View assigned queues, call patients
  - **Nurse/Staff**: Manage queues, assign rooms
  - **Cashier/Pharmacy**: Access specific queues

### 7.2 Data Protection
- Encrypt sensitive patient data
- GDPR/HIPAA compliance considerations
- Audit logging for all operations
- Input validation and sanitization

### 7.3 API Security
- Rate limiting on API endpoints
- CORS configuration
- SQL injection prevention
- XSS protection

## 8. Performance Optimization

### 8.1 Database Optimization
- Indexes on frequently queried columns
- Query optimization with proper joins
- Database connection pooling
- Read replicas for reporting queries

### 8.2 Caching Strategy
- Redis for real-time data caching
- Queue status caching (TTL: 30 seconds)
- Patient information caching
- Static asset caching

### 8.3 Frontend Optimization
- Lazy loading of queue data
- Debounced API calls
- Efficient DOM updates
- Image optimization

## 9. Deployment Architecture

### 9.1 Production Environment
```
Load Balancer (Nginx)
├── App Server 1 (PHP-FPM + Laravel)
├── App Server 2 (PHP-FPM + Laravel)
└── Database (MySQL Master-Slave)
    ├── Redis Cache
    └── File Storage
```

### 9.2 Development Environment
- Docker containers for consistent development
- Local MySQL database
- Redis for caching
- Node.js for asset compilation

## 10. Testing Strategy

### 10.1 Unit Tests
- Service layer business logic
- Model relationships and validations
- Utility functions

### 10.2 Integration Tests
- API endpoint testing
- Database operations
- Event handling

### 10.3 End-to-End Tests
- Complete user workflows
- Real-time updates
- Cross-browser compatibility

### 10.4 Performance Tests
- Load testing with concurrent users
- Database query performance
- Response time benchmarks

## 11. Monitoring & Logging

### 11.1 Application Monitoring
- Laravel Telescope for development debugging
- Application performance monitoring (APM)
- Error tracking and reporting

### 11.2 Business Metrics
- Queue wait times
- Patient throughput
- Doctor utilization rates
- Room occupancy statistics

### 11.3 System Health
- Database performance metrics
- Server resource monitoring
- API response times
- WebSocket connection health

## 12. Future Enhancements

### 12.1 Advanced Features
- Mobile app for patients
- SMS/WhatsApp notifications
- Appointment scheduling integration
- Digital check-in kiosks
- Voice announcement system

### 12.2 Analytics & Reporting
- Predictive wait time algorithms
- Staff performance analytics
- Patient flow optimization
- Peak hour predictions

### 12.3 Integration Capabilities
- Hospital Management System (HMS) integration
- Electronic Health Record (EHR) integration
- Payment gateway integration
- Insurance system integration

## 13. Implementation Timeline

### Phase 1: Core System (4-6 weeks)
- Database schema implementation
- Basic queue management
- Doctor-room assignments
- Staff dashboard

### Phase 2: Advanced Features (3-4 weeks)
- Real-time updates
- Public display board
- API development
- Mobile responsiveness

### Phase 3: Integration & Testing (2-3 weeks)
- System integration
- Performance optimization
- Security testing
- User acceptance testing

### Phase 4: Deployment & Training (1-2 weeks)
- Production deployment
- Staff training
- Documentation completion
- Go-live support

This technical specification provides a comprehensive foundation for building an advanced hospital queue management system that meets the requirements of handling multiple queue types, doctor room assignments, and real-time patient calling with room information.
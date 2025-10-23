# Project Requirements Document

## 1. Project Overview

We are building an **Advanced Hospital Queue Management System** to modernize the way patients, doctors, and staff interact during waiting periods. The system will let patients join service-specific queues (e.g., cardiology, pharmacy), display real-time queue status on public boards, and give doctors and cashiers an intuitive interface to call the next patient and reassign rooms. By centralizing these tasks in a single web application, we reduce manual overhead, cut down on patient wait times, and improve the overall service flow.

This solution is being built to replace paper tickets, manual announcements, and siloed spreadsheets. Our key objectives are: 1) **Efficiency**, by minimizing idle time for both patients and staff; 2) **Transparency**, through live updates and mobile-friendly displays; 3) **Security and Compliance**, by enforcing role-based access and audit logs; and 4) **Scalability**, with a clean architecture that supports multiple departments, real-time updates, and optional AI-powered wait-time predictions.

---

## 2. In-Scope vs. Out-of-Scope

### In-Scope (Version 1.0)
- User authentication and role-based access control (admin, doctor, cashier, pharmacy staff).
- MySQL database schema with tables for `patients`, `doctors`, `queues`, `rooms`, `queue_entries`, `doctor_room_assignments`.
- RESTful API endpoints to join a queue, call the next patient, assign rooms, and fetch queue status.
- Web-based frontend using reusable components (Blade or a JS framework) styled with Tailwind CSS.
- Real-time updates via WebSockets or a hosted push service (e.g., Pusher, Laravel Echo).
- Basic AI integration for estimated wait-time predictions (using a third-party API).
- Theming (light/dark mode) and WCAG-compliant accessibility support.
- Database migrations to version and apply schema changes.
- Input validation and centralized error handling with user-friendly messages.

### Out-of-Scope (Planned for Later Phases)
- Mobile-native apps (iOS/Android).
- Integration with external Electronic Health Record (EHR) systems.
- Advanced analytics dashboards and reporting beyond real-time queue metrics.
- Offline mode or local fallback for network outages.
- Multi-tenant support for deploying the system to multiple hospitals from a single codebase.
- Billing and insurance claim processing.

---

## 3. User Flow

**Patient Journey**: A patient arrives at the hospital and scans a QR code or visits a web link to open the queue portal. They select the service they need (e.g., lab, pharmacy) and click “Join Queue.” The system instantly assigns them a ticket number and displays their position. While they wait, a digital board in the waiting area updates in real time, showing all active queues and the next ticket to be called.

**Staff Journey**: A doctor or cashier logs in with their credentials and lands on a dashboard showing the queues relevant to their role. They see pending patients, current room assignments, and estimated wait times. When ready, they click “Call Next Patient,” which triggers a backend API call, updates the patient’s status to “called,” and broadcasts an event so that all connected display boards refresh automatically. If the doctor moves rooms, they use the “Assign Room” feature to update their location in the system.

---

## 4. Core Features

- **Authentication & RBAC**: Secure login with role-based permissions (admin, doctor, cashier, pharmacy). 
- **Queue Management**: Create, view, and update multiple simultaneous queues.
- **Join Queue**: Public endpoint for patients to select a service and get a ticket.
- **Call Next Patient**: Staff interface to advance the queue and notify clients.
- **Doctor-Room Assignment**: Dynamic tracking of which room each doctor is in.
- **Real-Time Notifications**: WebSocket events to update display boards and dashboards instantly.
- **RESTful API**: Endpoints for all key actions, protected by authentication middleware.
- **Reusable UI Components**: Display boards, ticket views, dashboards, built with Tailwind CSS.
- **Database Migrations**: Version-controlled schema changes for MySQL.
- **Input Validation & Error Handling**: Centralized validators and custom exception handling.
- **Theming & Accessibility**: Light/dark modes and WCAG AA compliance.
- **AI-Powered Wait Time Estimation** (optional): Integrate with an AI service to predict queue delays.
- **Internationalization (i18n)**: Support for multiple languages via translation files.

---

## 5. Tech Stack & Tools

- **Backend Framework**: PHP 8.1+ (Laravel 9.x or Symfony 6.x for MVC structure).
- **Database**: MySQL 8.x with InnoDB engine.
- **ORM & Migrations**: Eloquent (Laravel) or Doctrine (Symfony).
- **Authentication**: Laravel Sanctum/Fortify or custom JWT solution.
- **Frontend**: Blade templates with Alpine.js or React/Vue (separate SPA) styled with Tailwind CSS.
- **Real-Time Layer**: Pusher + Laravel Echo or self-hosted WebSockets (Swoole/RoadRunner).
- **AI Integration**: PHP OpenAI client (for GPT-based wait-time predictions).
- **Development Tools**: Composer, PHPStan (static analysis), PHPUnit (testing), Git.
- **IDE Plugins**: PHPStorm with Laravel plugin or VS Code with PHP Intelephense.

---

## 6. Non-Functional Requirements

- **Performance**: 
  • API response time under 200 ms for common queries.
  • Page load under 2 seconds on a standard hospital network.
- **Scalability**: Support 100 concurrent staff users and 1,000 waiting patients in peak load.
- **Security**: 
  • Enforce RBAC on every endpoint.
  • Protect against SQL injection (use prepared statements).
  • CSRF tokens for form submissions.
  • HTTPS encryption for all traffic.
- **Compliance**: 
  • Audit logs of queue operations (who called which patient and when).
  • Data retention and privacy in line with HIPAA (if in US) or local regulations.
- **Usability**: 
  • WCAG AA accessibility.
  • Responsive design for tablets and kiosks.
  • Keyboard navigation and ARIA labels.

---

## 7. Constraints & Assumptions

- Must use PHP 8.1+ and MySQL 8.x.
- Real-time updates rely on a stable WebSocket service (Pusher or self-hosted).
- AI wait-time predictions depend on third-party API availability and network latency.
- Hospital staff have basic computer skills and access to modern browsers.
- The environment will use `.env` files for secrets and configuration.
- No offline operation; a live network connection is assumed.

---

## 8. Known Issues & Potential Pitfalls

- **Concurrency Conflicts**: Two staff members calling “next patient” simultaneously could skip or duplicate tickets. Mitigation: wrap queue-advance logic in a database transaction and use row-level locking.
- **WebSocket Downtime**: If real-time service fails, displays won’t update. Mitigation: implement a polling fallback (e.g., refresh every 5 seconds).
- **API Rate Limits**: AI service limits may cause wait-time estimation failures. Mitigation: cache recent predictions and degrade gracefully (show “estimation unavailable”).
- **Data Integrity**: Manual DB updates could desynchronize doctor‐room assignments. Mitigation: restrict direct DB access and require all changes through migrations or the API.
- **Accessibility Gaps**: Some UI components might lack ARIA attributes. Mitigation: add automated accessibility checks (e.g., axe) in CI.

---

This document serves as the definitive guide for the AI model to generate subsequent technical artifacts—Tech Stack Document, Frontend Guidelines, Backend Structure, App Flow diagrams, File Structure rules, and IDE configurations—without requiring further clarifications.
## HotelMate – Hotel Management System

HotelMate  is a full-stack hotel management application built using Java, Spring Boot, MySQL, and React. The project focuses on simplifying hotel operations through efficient room management, booking workflows, secure authentication, and role-based access control.

### Key Features
- **User Authentication:** Secure JWT-based authentication using Spring Security and custom JWT filters.
- **Role-Based Access Control:** Different access permissions for users and administrators.
- **OTP Verification:** OTP-based user registration and password recovery.
- **Room Management:** Manage hotel rooms, room details, availability, and pricing.
- **Booking Management:** Complete room reservation workflows with availability validation.
- **Concurrency Handling:** Transactional booking operations to prevent overlapping reservations and double bookings.
- **RESTful APIs:** Designed and implemented 15+ REST APIs for hotel management operations.
- **Database Management:** MySQL integration using Spring Data JPA and Hibernate.
- **AI Integration:** Spring AI integration to explore AI-powered application functionality.
- **Containerization:** Docker support for consistent application deployment.

### Technology Stack
- **Backend:** Java 17, Spring Boot, Spring Data JPA, Hibernate
- **Frontend:** React, Tailwind CSS
- **Database:** MySQL
- **Security:** Spring Security, JWT, OTP
- **AI:** Spring AI
- **DevOps:** Docker

## DevOps Workflow

As part of the DOSS-TH CIE-01 DevOps demonstration, the project workflow covers:

**Git → Jenkins → Docker → Kubernetes → Prometheus → Grafana**

Git pushes to the `main` branch trigger the Jenkins CI/CD pipeline for automated integration and deployment testing.

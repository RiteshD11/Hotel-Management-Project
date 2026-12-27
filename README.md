# HotelMate – Full-Stack Hotel Management System

HotelMate is a full-stack hotel management application developed using Java, Spring Boot, MySQL, and React. It streamlines hotel operations by providing room management, reservation handling, user authentication, and administrative functionalities. The application focuses on secure access, reliable booking workflows, and efficient database management.

## Key Features

- **Authentication & Authorization:** Secure JWT-based authentication using Spring Security and custom JWT filters.
- **Role-Based Access Control:** Separate permissions and functionalities for users and administrators.
- **OTP Verification:** OTP-based user registration and password recovery.
- **Room Management:** Manage room details, categories, pricing, and availability.
- **Booking & Reservations:** End-to-end room booking and reservation management with availability validation.
- **Concurrency Handling:** Transactional booking operations using `@Transactional` to prevent overlapping reservations and double bookings.
- **RESTful API Development:** Designed and implemented 15+ REST APIs for various hotel management operations.
- **Database Management:** MySQL integration using Spring Data JPA and Hibernate.
- **AI Integration:** Spring AI integration for exploring AI-powered application capabilities.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Java 17, Spring Boot |
| Frontend | React, Tailwind CSS |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| Security | Spring Security, JWT |
| Verification | OTP |
| AI | Spring AI |
| DevOps | Docker, Kubernetes |
| CI/CD | Jenkins |
| Monitoring | Prometheus, Grafana |

## DevOps & CI/CD

The project also serves as part of the DOSS-TH CIE-01 DevOps demonstration.

**Workflow:**

Git → Jenkins → Docker → Kubernetes → Prometheus → Grafana

- Configured Jenkins CI/CD integration with GitHub.
- Git pushes to the `main` branch automatically trigger the Jenkins pipeline.
- Integrated containerization and Kubernetes deployment workflows.
- Configured Prometheus and Grafana for monitoring and visualization.
- Performed multiple pipeline execution and integration tests.

## Deployment

**Live Application:** https://hotel-management-h.vercel.app/

**GitHub Repository:** https://github.com/Kshitijkolekar555/Hotel-Management-Project


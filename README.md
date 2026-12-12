# Microservices Architecture | Java & Spring Boot

[![Java](https://img.shields.io/badge/Java-Backend-orange?logo=openjdk)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Microservices-6DB33F?logo=springboot)](https://spring.io/projects/spring-boot)
[![Architecture](https://img.shields.io/badge/Architecture-Microservices-blue)](https://microservices.io/)
[![GitHub](https://img.shields.io/badge/Source-GitHub-black?logo=github)](https://github.com/SantoshNarasimha/MicroService)

A modular, service-oriented backend application demonstrating the implementation of **Microservices Architecture** using Java and the Spring ecosystem. The system separates business capabilities into independently manageable services and incorporates service discovery and centralized configuration.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Microservices](#microservices)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Core Concepts](#core-concepts)
- [Getting Started](#getting-started)
- [Service Execution](#service-execution)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Project Overview

The objective of this project is to design and implement a distributed backend application following Microservices Architecture principles.

Rather than developing the entire application as a single monolithic system, the application is decomposed into smaller, logically independent services, each responsible for a specific business capability.

The system consists of dedicated services for user management, hotel management, and rating management, supported by service registration and centralized configuration components.

This architecture provides a foundation for modular development, independent service management, and improved maintainability.

## Architecture

The application follows a distributed service-oriented architecture in which individual services operate independently and collaborate to deliver application functionality.

### High-Level Architecture

```mermaid
flowchart TB
    Client["Client / API Consumer"]

    subgraph Infrastructure["Infrastructure Services"]
        Config["Config Server"]
        Registry["Service Registry"]
    end

    subgraph Application["Business Microservices"]
        User["User Service"]
        Hotel["Hotel Service"]
        Rating["Rating Service"]
    end

    Client --> User
    User --> Hotel
    User --> Rating

    User -. Registration .-> Registry
    Hotel -. Registration .-> Registry
    Rating -. Registration .-> Registry

    User -. Configuration .-> Config
    Hotel -. Configuration .-> Config
    Rating -. Configuration .-> Config
```

*Conceptual architecture illustrating the major project components. Actual communication and registration depend on the service configurations.*

## Microservices

### 1. User Service

Responsible for user-related business operations.

**Responsibilities:**
- User information management.
- User-related API operations.
- Integration with hotel and rating services.
- Aggregation of information from dependent services, where configured.

### 2. Hotel Service

Responsible for hotel-related business operations.

**Responsibilities:**
- Hotel information management.
- Hotel-related API operations.
- Providing hotel information to dependent services.

### 3. Rating Service

Responsible for managing ratings and reviews.

**Responsibilities:**
- Rating and review management.
- Hotel rating information.
- Providing rating information to dependent services.

### 4. Service Registry

Provides service registration and discovery capabilities.

**Responsibilities:**
- Registering service instances.
- Enabling service discovery.
- Supporting communication between registered services.
- Managing service availability information.

### 5. Config Server

Provides centralized configuration management for the microservices ecosystem.

**Responsibilities:**
- Centralizing application configuration.
- Managing service-specific properties.
- Supporting externalized configuration.
- Reducing configuration duplication across services.

---

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Java |
| Backend Framework | Spring Boot |
| Cloud Framework | Spring Cloud |
| Architecture | Microservices |
| API Communication | REST |
| Service Discovery | Service Registry |
| Configuration Management | Spring Cloud Config |
| Build Management | Maven |
| API Testing | Postman |
| Development Environment | IntelliJ IDEA |

*The technology list should be reconciled with the actual dependencies in the project build files.*

## Project Structure

```text
MicroService/
│
├── Config-Server/
│   └── Centralized configuration service
│
├── ConfigServer/
│   └── Configuration-related project resources
│
├── ServiceRegistry/
│   └── Service registration and discovery
│
├── UserService/
│   └── User management and service integration
│
├── HotelService/
│   └── Hotel management operations
│
├── RatingService/
│   └── Rating and review operations
│
├── .gitignore
│
└── README.md
```

## Core Engineering Concepts

This project demonstrates several important backend engineering concepts:

- **Microservices Architecture:** Decomposition of application functionality into independent services.
- **Service Discovery:** Dynamic registration and discovery of service instances.
- **Centralized Configuration:** Externalized configuration management across services.
- **REST API Development:** Communication through RESTful interfaces.
- **Inter-Service Communication:** Collaboration between independent backend services.
- **Modular Design:** Separation of business responsibilities.
- **Distributed System Design:** Understanding the challenges of building and managing distributed applications.

## Getting Started

### Prerequisites

Ensure the following development tools are installed:

- Java Development Kit (JDK)
- Apache Maven
- Git
- IntelliJ IDEA or Eclipse
- Postman

### 1. Clone the Repository

```bash
git clone https://github.com/SantoshNarasimha/MicroService.git
```

### 2. Navigate to the Project

```bash
cd MicroService
```

### 3. Import the Projects

Import the individual microservice directories into your preferred Java IDE.

Ensure that the required configuration files and dependencies are available.

### 4. Build the Services

For Maven-based services, navigate to each service directory and execute:

```bash
mvn clean install
```

### 5. Configure the Services

Before execution, verify:

- Application port configurations.
- Config Server connection details.
- Service Registry connection details.
- Inter-service communication URLs.
- Database connection properties, if applicable.

### 6. Start the Services

Start the infrastructure services before the business services:

1. Config Server
2. Service Registry
3. Hotel Service
4. Rating Service
5. User Service

Verify that each service starts successfully and registers with the service registry where configured.

---

## Future Enhancements

The architecture can be extended with additional production-oriented capabilities:

- API Gateway for centralized routing.
- Spring Security and JWT-based authentication.
- Docker containerization.
- Kubernetes-based orchestration.
- Centralized logging and monitoring.
- Distributed tracing.
- Circuit breaker and fault tolerance.
- Automated unit and integration testing.
- CI/CD pipeline integration.

## Learning Outcomes

The project provides practical exposure to:

- Designing Java-based distributed applications.
- Developing modular backend services.
- Implementing service discovery mechanisms.
- Managing centralized application configurations.
- Building REST-based service integrations.
- Understanding scalability and maintainability in distributed systems.

--- project useful, consider giving it a star!

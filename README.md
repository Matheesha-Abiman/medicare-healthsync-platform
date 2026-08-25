# 🏥 MediCare HealthSync — Microservices Platform Repository


Parent repository for the MediCare HealthSync infrastructure and platform layer. It connects the API Gateway, Config Server, and Eureka Service Registry through Git Submodules.

## Student Information

| Field | Details |
|---|---|
| Student Name | Matheesha Abiman |
| Student Number | 241722050 |
| Slack Handle | [YOUR SLACK HANDLE - OPTIONAL] |
| GCP Project ID | `[YOUR GCP PROJECT ID]` |

 
## Project Description

The platform layer provides the infrastructure services required to connect and manage the MediCare HealthSync business microservices.


## 🏛️ Ecosystem Architecture

```
MediCare HealthSync Platform (Port 7000 Gateway / 9000 Config / 9001 Registry)
├── 🌉 healthsync-api-gateway      (Port 7000 - Reactive Traffic Routing & CORS)
├── ⚙️ healthsync-config-server    (Port 9000 - Centralized Spring Cloud Config)
└── 📡 healthsync-service-registry  (Port 9001 - Netflix Eureka Discovery Server)
```

## Architecture

```text
Web Application
      |
      v
API Gateway :7000
      |
      v
Eureka Service Registry :9001
      |
      +--> Patient Service :8000
      +--> Doctor Service :8001
      +--> Appointment Service :8002

Config Server :9000
      |
      +--> Centralized configuration
```
 

## 🔗 Git Submodules in this Repository

| Component | Submodule Repository Link | Description |
| :--- | :--- | :--- |
| **API Gateway** | [healthsync-api-gateway](https://github.com/Matheesha-Abiman/healthsync-api-gateway) | Reactive routing gateway forwarding requests to microservices on port 7000 |
| **Config Server** | [healthsync-config-server](https://github.com/Matheesha-Abiman/healthsync-config-server) | Centralized property store for Spring Boot microservices on port 9000 |
| **Service Registry** | [healthsync-service-registry](https://github.com/Matheesha-Abiman/healthsync-service-registry) | Eureka Discovery Server registering active service instances on port 9001 |

---


## Technology Stack

- Java
- Spring Boot 3
- Spring Cloud
- Maven
- REST APIs
- Git and GitHub
- Google Cloud Platform (GCP)

## Getting Started

### Prerequisites

- JDK 21 or 25
- Maven
- Git
- MySQL and/or MongoDB as required by the service
- Node.js and npm for the web application
- GCP access for cloud deployment

### Clone

```bash
git clone <REPOSITORY_URL>
cd <REPOSITORY_FOLDER>
```

### Clone With Submodules

```bash
git clone --recurse-submodules https://github.com/Matheesha-Abiman/medicare-healthsync-platform.git
cd medicare-healthsync-platform
```

Or initialize submodules after cloning:

```bash
git submodule update --init --recursive



## 📦 Complete 9-Repository Polyrepo Blueprint

### Parent Repositories
- 🌐 [medicare-healthsync-platform](https://github.com/Matheesha-Abiman/medicare-healthsync-platform) *(Infrastructure Parent)*
- 💼 [medicare-healthsync-services](https://github.com/Matheesha-Abiman/medicare-healthsync-services) *(Business Microservices Parent)*

### Frontend Web Application
- 🖥️ [medicare-healthsync-webapp](https://github.com/Matheesha-Abiman/medicare-healthsync-webapp) *(Next.js 15 / React 19 / TailwindCSS)*

### Platform Submodules
- 🌉 [healthsync-api-gateway](https://github.com/Matheesha-Abiman/healthsync-api-gateway)
- ⚙️ [healthsync-config-server](https://github.com/Matheesha-Abiman/healthsync-config-server)
- 📡 [healthsync-service-registry](https://github.com/Matheesha-Abiman/healthsync-service-registry)

### Microservices Submodules
- 📋 [healthsync-appointment-service](https://github.com/Matheesha-Abiman/healthsync-appointment-service)
- 👨‍⚕️ [healthsync-doctor-service](https://github.com/Matheesha-Abiman/healthsync-doctor-service)
- 👤 [healthsync-patient-service](https://github.com/Matheesha-Abiman/healthsync-patient-service)

---

 ```

## Repository Role

This is the Backend Platform Parent Repository for the MediCare HealthSync Polyrepo architecture.

---

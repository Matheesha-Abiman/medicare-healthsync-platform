# 🏥 MediCare HealthSync — Microservices Platform Repository

Parent super-repository for the **MediCare HealthSync Infrastructure & Platform Layer**. This repository orchestrates foundational microservice components using **Git Submodules** in a clean **Polyrepo Architecture**.

---

## 🏛️ Ecosystem Architecture

```
MediCare HealthSync Platform (Port 7000 Gateway / 9000 Config / 9001 Registry)
├── 🌉 healthsync-api-gateway      (Port 7000 - Reactive Traffic Routing & CORS)
├── ⚙️ healthsync-config-server    (Port 9000 - Centralized Spring Cloud Config)
└── 📡 healthsync-service-registry  (Port 9001 - Netflix Eureka Discovery Server)
```

---

## 🔗 Git Submodules in this Repository

| Component | Submodule Repository Link | Description |
| :--- | :--- | :--- |
| **API Gateway** | [healthsync-api-gateway](https://github.com/Matheesha-Abiman/healthsync-api-gateway) | Reactive routing gateway forwarding requests to microservices on port 7000 |
| **Config Server** | [healthsync-config-server](https://github.com/Matheesha-Abiman/healthsync-config-server) | Centralized property store for Spring Boot microservices on port 9000 |
| **Service Registry** | [healthsync-service-registry](https://github.com/Matheesha-Abiman/healthsync-service-registry) | Eureka Discovery Server registering active service instances on port 9001 |

---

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

## 🚀 Cloning & Local Setup

Clone this parent repository along with all its initialized submodules:

```bash
git clone --recurse-submodules https://github.com/Matheesha-Abiman/medicare-healthsync-platform.git
cd medicare-healthsync-platform
```

If cloned without `--recurse-submodules`:
```bash
git submodule update --init --recursive
```

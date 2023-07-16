# Guardian-Nexus

An orchestrator of distributed system services focused on secure authentication, structured data management, and continuous operational auditing.

Guardian-Nexus is a comprehensive framework designed to manage and secure complex, distributed systems. It acts as a central orchestrator for services responsible for identity management, data persistence, operational health monitoring, and audit tracking. By integrating secure security modules, structured data handling, and comprehensive logging utilities, Guardian-Nexus ensures that distributed systems operate reliably, securely, and transparently.

## 🛡️ Features

*   **Secure Authentication & Access:** Implements specialized modules for handling system authentication flows and security auditing procedures.
*   **Structured Data Management:** Provides robust repositories and parsing utilities for structured data storage (leveraging SQL and SQLite device integration).
*   **Operational Auditing:** Features continuous auditing capabilities focused on system drift and state management (`drift.go`, `metadata.go`).
*   **Distributed Coordination:** Core capabilities for coordinating service interactions and managing distributed goals (`coordinator.go`, `service.go`).
*   **API Hub:** Exposure of services through an application layer, including specialized clients (e.g., Gemini client integration).
*   **System Utilities:** Built-in tools for time calculation, feed generation, data formatting, and network resource identification.
*   **Comprehensive Testing:** Extensive use of unit and integration tests to guarantee the reliability and correctness of all system components, including server, core logic, and database interactions.

## ⚙️ Architecture

Guardian-Nexus is built around a core system that separates accountability, persistence, and orchestration.

### Core Components

The system revolves around the following logical pillars:

1.  **Core Services (`src/core`):** Defines the central architectural mandates, synchronization protocols, system health models, and data classification. This includes components for core services, coordination logic, metadata management, lock handling, and system drift monitoring.
2.  **Data Persistence (`src/db`):** Interfaces for interacting with different data stores, handling structured SQL and localized SQLite device repositories.
3.  **API Interface (`src/api`):** Handles external communication, including secure access controls and integration logic for external services (e.g., Gemini client).
4.  **System Utilities (`src/utils`):** A collection of generalized tools for environment introspection, data formatting, network handling, and feeding operational reports (e.g., formatters, feed generators, nomaps analyzer).
5.  **Testing Suite:** The codebase is heavily validated by a dedicated testing suite, ensuring stability and integrity across core logic, services, and external interactions (e.g., HTTP server tests, security simulations, type checking).

## 🚀 Setup and Installation

### Prerequisites

*   Go (1.x or later) environment.

### Installation

Clone the repository and set up the required dependencies:

```bash
git clone https://github.com/sherfries129/Guardian-Nexus.git
cd Guardian-Nexus
go mod tidy
```

### Running the System

The system can be initialized using the bootstrap mechanism to set up necessary foundational services.

```bash
go run src/bootstrap.go
```

### Execution Examples

Interaction with managed services can be initialized through specialized interfaces within the `/api` directory, such as the hub security services.

To inspect operational integrity, the framework provides modules for reading and auditing critical system states.

## 📚 Contributing

Contributions are welcome. Please ensure that all new features are accompanied by adequate testing to maintain the integrity and reliability of the distributed system. New audit policies should be documented in `security_audit.yaml` and reflect the core `drift` principles.
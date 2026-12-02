# Architecture

PhishX is engineered with security, scalability, and strict tenant isolation at its core. The platform utilizes a robust, containerized microservices architecture to ensure high availability and maintainability.

![Architecture Diagram](screenshots/architecture.png)

## Dual-Plane Architecture

PhishX employs a logical dual-plane separation to enforce security boundaries:
- **Admin/SOC Plane**: Dedicated to platform operators and Security Operations Centers (SOC). This plane handles organizational style configuration, user management, and risk metric monitoring.
- **App/Simulation Plane**: The customer-facing environment where employees interact with a simulated inbox, process emails, and view their individual risk scores and training content.

This strict separation ensures that tenant data is isolated and establishes a robust security perimeter around administrative functions.

## Microservices Backend

The backend is composed of meticulously orchestrated microservices communicating over an isolated internal network:
- **API Gateway**: Acts as the central entry point, routing requests, and enforcing robust JWT-based authentication and authorization.
- **Phishing Generator**: A specialized service responsible for generating realistic phishing content dynamically by leveraging organizational context.
- **Agent Engine**: The core simulation service that manages interaction logic, evaluates user responses, and delivers targeted training content.
- **Simulation Portal**: Serves the user-facing frontend interface, delivering a seamless, responsive experience.

![API Connector](screenshots/API_connector.png)

## AI/LLM Pipeline

At the heart of PhishX's dynamic content generation is a sophisticated AI/LLM pipeline designed with absolute data privacy in mind.

- **Local LLM Inference**: Powered by **Ollama**, ensuring that all LLM inference happens entirely on-premise or within the secure cloud environment.
- **Zero-PII Guarantee**: The architecture is fundamentally a zero-PII (Personally Identifiable Information) system. Because the LLM runs locally within the isolated infrastructure, no personal data, email samples, or sensitive organizational information is ever transmitted to an external third-party provider.

## Component Diagram

```mermaid
flowchart TD
    subgraph Clients
        AdminUser[Admin / SOC User]
        CustomerUser[Employee / Target]
    end

    subgraph Frontend Interfaces
        AdminUI[Admin Dashboard]
        AppUI[Simulation Portal]
    end

    subgraph Microservices Backend
        Gateway[API Gateway]
        PhishingGen[Phishing Generator]
        AgentEng[Agent Engine]
    end

    subgraph AI Pipeline
        Ollama[Ollama Local LLM]
    end

    subgraph Data Layer
        DB[(PostgreSQL DB)]
    end

    AdminUser --> AdminUI
    CustomerUser --> AppUI

    AdminUI --> Gateway
    AppUI --> Gateway

    Gateway --> PhishingGen
    Gateway --> AgentEng

    PhishingGen --> Ollama
    AgentEng --> Ollama

    Gateway --> DB
    PhishingGen --> DB
    AgentEng --> DB
```

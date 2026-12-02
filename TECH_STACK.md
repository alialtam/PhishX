# Tech Stack

The PhishX platform is engineered using a modern, containerized microservices stack, chosen specifically for high performance, scalability, and security.

![Architecture Context](screenshots/architecture.png)

### Frontend
- **React & Vite**: Chosen for building high-performance, dynamic user interfaces for both the Admin and User dashboards. Vite ensures lightning-fast build times and a smooth developer experience.
- **Tailwind CSS**: Utilized for rapid, consistent, and highly maintainable utility-first styling, ensuring a polished, responsive design across all devices.

### Backend Microservices
- **FastAPI**: Selected as the core framework for the API Gateway and microservices due to its exceptional asynchronous performance, automatic OpenAPI documentation, and robust validation capabilities.
- **Python**: The primary language for backend services, providing a rich ecosystem for AI integration and data processing.

### Data & Authentication
- **PostgreSQL**: The primary relational database, used to manage complex multi-tenant data securely, enforcing strict relational integrity.
- **SQLAlchemy**: Employed as the Object-Relational Mapper (ORM) to interface with PostgreSQL efficiently and securely.
- **JWT Authentication**: Implemented to provide stateless, secure, and easily verifiable authentication and authorization across the entire microservices ecosystem.

### AI & Inference
- **Ollama**: Chosen to power local LLM inference. This drives the high-speed, dynamic content generation pipeline while guaranteeing zero-PII leakage, as all data processing occurs entirely within the internal network without relying on external cloud APIs.

### Infrastructure & Orchestration
- **Docker & Docker Compose**: Extensively used to containerize the applications and orchestrate the various microservices (Gateway, Phishing Generator, Agent Engine, Databases), ensuring absolute environment consistency from development to production.

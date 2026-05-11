## Modernising the GLMS Monolith into a Service-Oriented Architecture

This guided activity helps students progressively transform their Part 2 monolithic ASP.NET Core MVC application into a modern Service-Oriented Architecture (SOA) solution using APIs, Docker, automated testing, and containerization.

---

# Learning Outcomes

By the end of this activity students should be able to:

- Build and test ASP.NET Core Web APIs
- Separate frontend and backend responsibilities
- Consume APIs using HttpClient
- Implement authentication using JWT
- Create automated integration tests
- Containerize applications using Docker
- Orchestrate multi-container environments using Docker Compose

---

# Phase 1 — Build a Simple Web API

## Objective
Create a basic ASP.NET Core Web API project that exposes REST endpoints for Contracts.

## Student Tasks
- Create a new ASP.NET Core Web API project
- Implement:
  - GET all contracts
  - GET contract by ID
  - POST new contract
- Return JSON responses
- Test endpoints using Swagger

## Key Concepts
- REST APIs
- HTTP verbs
- JSON serialization
- Swagger/OpenAPI

## Suggested Resources
- Microsoft Web API Tutorial  
  https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-10.0

- ASP.NET Core Documentation  
  https://learn.microsoft.com/en-us/aspnet/core/

---

# Phase 2 — Separate MVC from the Database

## Objective
Refactor the MVC application so it no longer connects directly to SQL Server.

## Student Tasks
- Remove DbContext usage from MVC controllers
- Use HttpClient to consume API endpoints
- Deserialize JSON responses
- Display API data in MVC Views

## Key Concepts
- Separation of Concerns
- Service-Oriented Architecture
- Frontend vs Backend responsibilities
- HttpClient usage

## Mini Challenge
Disable all direct SQL access inside the MVC project.

---

# Phase 3 — Add Authentication

## Objective
Secure API endpoints using JWT Authentication.

## Student Tasks
- Implement JWT authentication in the API
- Generate JWT tokens
- Pass JWT tokens using HttpClient
- Secure protected endpoints

## Key Concepts
- Authentication
- Authorization
- Bearer Tokens
- API Security

## Suggested Resource
- ASP.NET Core Web API Course  
  https://codewithmukesh.com/courses/dotnet-webapi-zero-to-hero/

---

# Phase 4 — Automated Integration Testing

## Objective
Create automated tests that validate running API endpoints.

## Student Tasks
- Create integration tests using xUnit
- Call live API endpoints automatically
- Assert:
  - HTTP status codes
  - JSON responses
  - Returned data

## Suggested Tests
- GET /api/contracts
- POST /api/contracts
- Invalid request handling

## Key Concepts
- Integration Testing
- Automated Testing
- API Verification
- CI/CD readiness

## Suggested Resource
- Testing ASP.NET Core Services with xUnit  
  https://dev.to/jsheridanwells/testing-an-asp-net-core-service-with-xunit-12mj

---

# Phase 5 — Dockerize the Application

## Objective
Containerize the Web API and MVC frontend using Docker.

## Student Tasks
- Create Dockerfiles for:
  - API project
  - MVC project
- Build Docker images
- Run containers locally

## Key Concepts
- Containers
- Docker Images
- Environment Consistency
- Multi-stage Builds

## Suggested Resources
- ASP.NET Core in a Container  
  https://code.visualstudio.com/docs/containers/quickstart-aspnet-core

- ASP.NET Core Meets Docker Tutorial  
  https://www.youtube.com/watch?v=UT9l_UfhexE

---

# Phase 6 — Full Ecosystem Deployment with Docker Compose

## Objective
Deploy the complete GLMS ecosystem using Docker Compose.

## Student Tasks
Create a docker-compose.yml file containing:

- SQL Server container
- Web API container
- MVC frontend container

Students must:
- Configure internal Docker networking
- Ensure containers communicate correctly
- Verify application functionality

## Key Concepts
- Container Orchestration
- Docker Networking
- Cloud-Native Deployment
- Multi-container Systems


# Additional Learning Resources

## Microsoft Learn
https://learn.microsoft.com/en-us/aspnet/core/

## Docker Documentation
https://docs.docker.com/

## ASP.NET Core and Docker Guide
https://medium.com/@teo.levy/getting-started-with-asp-net-core-docker-guide-for-beginners-d62af654881a

## Developing .NET Apps with Docker
https://www.youtube.com/watch?v=INw6nJh9unc

---

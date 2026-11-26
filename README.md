# Blog Microservices Architecture (`blog-micro`)

## Project Description
A distributed microservices-based blogging backend built with Java 17 and Spring Boot. The system decomposes monolithic blogging workflows into independently deployable services coordinated through Netflix Eureka Service Discovery and routed centrally via Spring Cloud API Gateway.

## Tech Stack Used
- **Language:** Java 17
- **Frameworks:** Spring Boot, Spring Cloud Netflix Eureka, Spring Cloud API Gateway, Spring Web, Spring Data JPA
- **Database:** MySQL
- **Build & API Tools:** Maven, RESTful APIs, Postman

## Key Features & Architecture
- **Service Discovery (`blog-app-server`):** Centralized Eureka registry enabling dynamic service registration and health monitoring.
- **API Gateway (`blog-app-api-gateway`):** Single entry point handling external HTTP routing and load balancing across downstream services.
- **User Service (`blog-app-user`):** Manages user registration, profile CRUD operations, and user metadata.
- **Post Service (`blog-app-post`):** Handles article creation, updates, retrieval, and author associations.
- **Category & Comment Services (`blog-app-category`, `blog-app-comment`):** Decoupled microservices managing post taxonomies and nested discussion threads.

## Setup & Installation
1. Clone: `git clone https://github.com/Lrssrrb/blog-micro.git && cd blog-micro`
2. Configure MySQL credentials in `src/main/resources/application.properties` for each service.
3. Start `blog-app-server` first, then `blog-app-api-gateway`, followed by `blog-app-user`, `blog-app-post`, `blog-app-category`, and `blog-app-comment`.
# Sales Management System

![Sales Management System — Thymeleaf views, Spring MVC, JPA repositories and H2](docs/images/project-overview.png)

A Spring Boot web application for sales representatives to manage consumers, purchased products, and sales meetings. The project demonstrates layered Java application design, model-view-controller architecture, session-based login, and relational data persistence.

[Features](#features) · [Architecture](#architecture) · [Data model](#data-model) · [Getting started](#getting-started) · [Testing](#testing)

## Overview

The application was built as a practical sales representative project. It organizes sales-related information around a representative and their associated consumer records, allowing products and meetings to be managed from server-rendered pages.

## Features

| Domain | Implemented functionality |
| --- | --- |
| Sales representatives | Log in and maintain representative context in an HTTP session. |
| Consumers | List, create, edit, delete, and inspect consumer details. |
| Purchased products | Record products associated with consumers and catalog entries, with update and delete forms. |
| Meetings | Create, list, update, and delete consumer meetings with date, type, and address information. |
| Product catalog | Persist product categories, names, and prices referenced by purchased products. |
| Web views | Render forms and lists using Thymeleaf with Bootstrap styling. |

## Technology stack

| Component | Technology |
| --- | --- |
| Language / runtime | Java 8 |
| Application framework | Spring Boot 2.7.3, Spring Web MVC |
| Persistence | Spring Data JPA, Hibernate |
| Database | H2 file-backed database; H2 console enabled in development configuration |
| View layer | Thymeleaf, HTML, CSS, Bootstrap references |
| Build tool | Maven with the included Maven Wrapper |
| Tests | Spring Boot Test / JUnit application context test |

## Architecture

Spring MVC maps browser requests to controllers such as `LoginController`, `ConsumerController`, `ProductController`, and `MeetingController`. Services encapsulate some operations, while controllers also use repositories directly. Repositories manage entities through Spring Data JPA.

```mermaid
flowchart LR
    Browser[Browser] --> Controllers[Spring MVC controllers]
    Controllers --> Session[HTTP session]
    Controllers --> Service[Application services]
    Controllers --> Repository[Spring Data JPA repositories]
    Service --> Repository
    Repository --> Entities[JPA entities]
    Repository --> DB[(H2 database)]
    Controllers --> Model[View model]
    Model --> View[Thymeleaf templates]
    View --> Browser
```

### Login flow

```mermaid
sequenceDiagram
    participant User as Sales representative
    participant Controller as LoginController
    participant Repo as SalesRepRepository
    participant DB as H2 database
    participant Session as HTTP session
    User->>Controller: POST /login
    Controller->>Repo: Find representative by submitted credentials
    Repo->>DB: Query representative
    DB-->>Repo: Representative result
    Repo-->>Controller: Matching record
    Controller->>Session: Store salesRep context
    Controller-->>User: Redirect to /consumers/list
```

The sequence illustrates the existing session establishment flow. The login implementation compares stored and submitted credentials directly, so a dedicated hashed-password authentication design is an important next step for a production system.

## Data model

```mermaid
erDiagram
    SALES_REP ||--o{ CONSUMER : manages
    CONSUMER ||--o{ PRODUCT : purchases
    CONSUMER ||--o{ MEETING : attends
    PRODUCT_CATALOG ||--o{ PRODUCT : specifies
    SALES_REP {
        long id PK
        string username
    }
    CONSUMER {
        long id PK
        string name
        string surname
        string address
    }
    PRODUCT {
        long id PK
        int number
        date buyDate
        string address
    }
    MEETING {
        long id PK
        string name
        date date
        string type
        string address
    }
    PRODUCT_CATALOG {
        long id PK
        string name
        string type
        double price
    }
```

The diagram shows the main associations declared in the JPA entities. Hibernate generates and updates the database schema according to the application configuration.

## Project structure

```text
sales-management-system/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/sale/Project/
    │   │   ├── controller/    # MVC request handlers
    │   │   ├── service/       # Consumer, product, meeting operations
    │   │   ├── repository/    # Spring Data JPA interfaces
    │   │   ├── model/         # Persistent entities
    │   │   └── form/          # Login form model
    │   └── resources/
    │       ├── templates/     # Thymeleaf views
    │       └── application.properties
    └── test/                  # Spring application context test
```

## MVC routes

These endpoints return server-rendered pages or redirects rather than a standalone REST JSON API.

| Method | Route | Operation |
| --- | --- | --- |
| `GET`, `POST` | `/login` | Render login form / submit representative credentials. |
| `GET` | `/consumers/list` | List the representative's consumers. |
| `GET`, `POST` | `/consumers/signup`, `/consumers/add` | Show and submit the consumer form. |
| `GET`, `POST` | `/consumers/edit/{id}`, `/consumers/update/{id}` | Edit a consumer. |
| `GET` | `/consumers/details/{id}`, `/consumers/delete/{id}` | Consumer details and deletion. |
| `GET`, `POST` | `/products/signup/{id}`, `/products/add/{id}` | Show and submit a product form for a consumer. |
| `GET`, `POST` | `/products/edit/{id}`, `/products/update/{id}` | Edit a purchased product. |
| `GET` | `/products/list`, `/products/delete/{id}` | Products list and deletion. |
| `GET`, `POST` | `/meetings/signup/{id}`, `/meetings/add/{id}` | Show and submit a meeting form for a consumer. |
| `GET`, `POST` | `/meetings/edit/{id}`, `/meetings/update/{id}` | Edit a meeting. |
| `GET` | `/meetings/list`, `/meetings/delete/{id}` | Meetings list and deletion. |

## Getting started

### Prerequisites

- JDK 8, as declared in `pom.xml`
- Internet access for Maven dependencies on first startup

```bash
git clone https://github.com/itu-itis21-gursu20/sales-management-system.git
cd sales-management-system
```

**Windows PowerShell**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux**

```bash
./mvnw spring-boot:run
```

The application uses the default Spring Boot HTTP port. Open `http://localhost:8080/login`.

### Development database and initial data

The tracked [`application.properties`](src/main/resources/application.properties) configures a file-backed H2 database at `jdbc:h2:file:~/salesrep_db` with automatic schema updates. You can override `spring.datasource.url`, `spring.datasource.username`, and `spring.datasource.password` using your own local development settings.

The source does not include an initial data migration or a sales representative registration view. For a fresh database, use the local H2 console at `http://localhost:8080/h2-console` with your configured development credentials and create a representative record in the generated sales representative table. Add catalog records as needed before testing product registration.

Use a disposable local database for experimentation with demo records.

## Testing

```powershell
# Windows
.\mvnw.cmd test
```

```bash
# macOS / Linux
./mvnw test
```

The existing test class verifies Spring application context initialization. The repository provides a starting point for additional repository, service and web-controller tests.

## Engineering notes and roadmap

This project demonstrates session handling, controller-service-repository separation, MVC redirects, JPA mapping and Thymeleaf rendering in a practical business domain.

The original development goals include a user administration interface, Spring Security integration, a more robust relational database configuration, meeting calendars, filtering, improved responsive layouts, deployment, and safe deletion workflows. Adding integration tests and strengthening authorization and input validation would further improve the application.

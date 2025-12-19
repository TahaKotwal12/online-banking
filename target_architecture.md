# Target Architecture for Modernizing Struts2 Application

## Architecture Overview

The proposed target architecture follows Clean Architecture principles and consists of multiple layers, each with distinct responsibilities. The backend will be built using Spring Boot, exposing REST APIs for consumption by a separated frontend (Angular or React).

## Component Responsibilities

1. **Controller Layer**: Handles incoming REST requests and outgoing responses. No business logic is implemented here.
2. **Application Service Layer**: Orchestrates business operations, interacts with domain layer, and manages transaction boundaries.
3. **Domain Layer**: Contains business entities, value objects, and business rules. This layer is independent of infrastructure concerns.
4. **Repository Layer**: Abstracts database interactions using Spring Data JPA or similar technology.
5. **Infrastructure Layer**: Implements external interactions (database, messaging, etc.) and contains configuration.

## Layered Diagram Explanation

1. **Controller Layer**
   - Receives REST requests
   - Calls appropriate application service methods
   - Handles response formatting

2. **Application Service Layer**
   - Implements business use cases
   - Coordinates domain objects
   - Manages transaction boundaries

3. **Domain Layer**
   - Contains business entities
   - Implements business rules
   - Independent of infrastructure

4. **Repository Layer**
   - Defines data access interfaces
   - Abstracts database operations

5. **Infrastructure Layer**
   - Implements repository interfaces
   - Contains database configuration
   - Manages external integrations

## Key Design Principles

1. **Separation of Concerns**: Each layer has distinct responsibilities
2. **Dependency Inversion**: High-level modules don't depend on low-level modules
3. **Testability**: Architecture facilitates unit and integration testing
4. **Maintainability**: Clear structure makes the system easier to understand and modify
5. **Scalability**: Layered architecture allows for horizontal scaling

## REST API Endpoints

### User Management
| Endpoint | HTTP Method | Input | Output |
|----------|-------------|-------|--------|
| /users/login | POST | Credentials | Authentication token |
| /users/{id} | GET | User ID | User details |
| /users/{id} | PUT | User ID, updated data | Updated user details |
| /users/{id}/password | PUT | User ID, old password, new password | Success status |

### Account Management
| Endpoint | HTTP Method | Input | Output |
|----------|-------------|-------|--------|
| /accounts | GET | - | List of accounts |
| /accounts/{id} | GET | Account ID | Account details |
| /accounts | POST | Account creation data | Created account details |
| /accounts/{id} | PUT | Account ID, updated data | Updated account details |

### Transaction Management
| Endpoint | HTTP Method | Input | Output |
|----------|-------------|-------|--------|
| /transactions | GET | - | List of transactions |
| /transactions/{id} | GET | Transaction ID | Transaction details |
| /transactions/deposit | POST | Deposit details | Transaction result |
| /transactions/withdrawal | POST | Withdrawal details | Transaction result |
| /transactions/transfer | POST | Transfer details | Transaction result |

### Admin Operations
| Endpoint | HTTP Method | Input | Output |
|----------|-------------|-------|--------|
| /admin/users | GET | - | List of users |
| /admin/users/{id} | PUT | User ID, updated data | Updated user details |
| /admin/accounts | GET | - | List of accounts |
| /admin/transactions | GET | - | List of transactions |

This target architecture provides a clean, maintainable, and scalable foundation for modernizing the Struts2 application using Spring Boot and REST APIs.

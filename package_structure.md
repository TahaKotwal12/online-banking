# Clean Spring Boot Project Package Structure

## Package Hierarchy
* com.example.onlinebanking
  * config
  * controller
  * dto
  * exception
  * repository
  * service
  * service/impl
  * util

## Responsibility of Each Package
* **config**: Configuration classes for the application (e.g., database, security, properties)
* **controller**: REST controllers handling incoming requests and sending responses
* **dto**: Data Transfer Objects used for input/output between controllers and services
* **exception**: Custom exception classes and handlers
* **repository**: Data access objects (interfaces extending Spring Data JPA)
* **service**: Service interfaces defining business operations
* **service/impl**: Implementations of service interfaces
* **util**: Utility classes for common functionality

## What Must Never Go Into Controllers
* Business logic
* Database operations
* Complex validation logic
* Transaction management

## Naming Conventions
* Package names: lowercase with no underscores (e.g., com.example.onlinebanking.service)
* Class names: PascalCase (e.g., UserService, AccountController)
* Interface names: PascalCase (e.g., UserRepository, AuthenticationService)
* DTO names: PascalCase with "DTO" suffix (e.g., UserDTO, AccountInfoDTO)
* Controller method names: descriptive verb-based names (e.g., getUserDetails, createNewAccount)

## Key Principles
* Separation of Concerns: Each package has distinct responsibilities
* REST-first design: Controllers focus on handling REST requests/responses
* DTO-based input/output: Controllers communicate with services using DTOs
* Explicit Service Layer: Business logic is encapsulated in service interfaces/implementations

# Legacy Struts2 Banking Application Details

## Assumptions
* JSP-based UI
* Hibernate DAOs for database interactions
* No REST APIs currently implemented
* Traditional Struts2 architecture with Action classes, ActionForms, and JSP pages

## 1. Core Business Modules

| Module | Description |
|--------|-------------|
| User | Manages customer information and authentication |
| Account | Handles account creation, management, and operations |
| Transaction | Manages financial transactions (deposits, withdrawals, transfers) |
| Admin | Handles administrative tasks (user management, system configuration) |
| Employee | Manages employee operations (client management, transaction processing) |

## 2. Key User Roles

| Role | Description |
|------|-------------|
| Admin | System administrator with full control over the application |
| Employee | Bank staff who perform various banking operations |
| Client/User | Customers who use the banking services |

## 3. Major Screens/Pages

| Screen/Page | Description |
|-------------|-------------|
| Login Portal | Entry point for different user roles (admin, employee, client) |
| Welcome Pages | Role-based landing pages after successful login |
| Account Management | Pages for managing client accounts |
| Transaction Pages | Pages for performing and viewing transactions |
| User Profile | Pages for viewing and updating user information |
| Change Password | Pages for changing passwords for different roles |

## 4. Critical Workflows

| Workflow | Description |
|----------|-------------|
| Login | Authentication process for different user roles |
| Account Creation | Process of creating new client accounts by employees |
| Transaction Processing | Workflow for deposit, withdrawal, and transfer operations |
| Password Change | Process for changing passwords for clients and employees |
| User Management | Admin workflow for managing user accounts and roles |

## 5. Database Interaction Patterns

1. **Hibernate ORM**: Used for database interactions through DAO layer
2. **DAO Pattern**: Data Access Objects (DAOs) encapsulate database operations
3. **CRUD Operations**: Basic create, read, update, delete operations performed through DAOs
4. **Transaction Management**: Hibernate handles transaction management for database operations
5. **Configuration**: Database configuration managed through hibernate.cfg.xml

This documentation provides an overview of the core business modules, user roles, major application screens, critical workflows, and database interaction patterns in the legacy Struts2 banking application.

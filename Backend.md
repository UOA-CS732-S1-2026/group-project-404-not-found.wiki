API Structure Evolution
=======================

Overview
--------

This page describes the evolution of the backend API architecture throughout the project development process. The API design went through four major refinement stages, starting from an initial feature-level definition and progressively evolving into a modular, scalable, and maintainable backend system.

* * * * *

1\. Initial API Definition
==========================

### *(First-meeting-output / second-suggestion-api)*
<img width="1016" height="901" alt="1 First-meeting-output" src="https://github.com/user-attachments/assets/1c197a00-9bfa-4b4e-a720-2d3a1cf9495f" />



Core Tasks
----------

Defined the foundational API endpoints required for the service by separating them into domain-based categories:

-   User
-   Course
-   Material
-   Marketplace
-   Authentication
-   My Profile

Key Improvements
----------------

-   Reflected practical business logic such as:
    -   User profile updates\
        `PATCH /api/users/:id`
    -   Filtering functionality\
        `?course=CS101&year=2026`
-   Separated permissions between:
    -   General user APIs
    -   Personal "My Profile" APIs
-   Organized APIs based on actual user interaction flows and service requirements.

* * * * *

2\. Architecture Design & Modularization
========================================

### *(API-basic-Structure-v1)*
<img width="18432" height="25085" alt="2 second-suggestion-api" src="https://github.com/user-attachments/assets/f6f20879-e702-475d-b7a8-d977d5441fdc" />



Core Tasks
----------

Evolved the API from a simple endpoint list into a structured backend architecture using the:

-   Router
-   Controller
-   DAO (Data Access Object)

pattern.

Key Improvements
----------------

### Separation of Concerns (SoC)

-   Split routing logic into domain-specific files:
    -   `api-auth.js`
    -   `api-me.js`
    -   `api-marketplace.js`
    -   etc.
-   Centralized route management through:
    -   `api.js`

This improved maintainability and readability.

### Middleware Integration

Introduced middleware layers for:

-   Authentication handling (`auth-middleware`)
-   Administrator authorization (`admin-middleware`)

This strengthened security and access control.

### Data Access Layer

Created a dedicated `data/` directory containing domain-based DAO files.

Benefits:

-   Isolated database logic
-   Improved code modularity
-   Easier future database migration and maintenance

* * * * *

3\. Admin Features & Advanced API Structure
===========================================

### *(Detailed API-basic-Structure-v1)*
<img width="13762" height="17268" alt="3 API-Structure-0504-v1" src="https://github.com/user-attachments/assets/3c836988-1cc4-4951-a176-f4fce51e6ec2" />



Core Tasks
----------

Expanded the system by implementing administrator-only API functionality for platform management.

Key Improvements
----------------

-   Managed admin routes separately using:

    ```
    router.use("/admin", ...)
    ```

-   Added administrator permissions for:
    -   User management
    -   Material management
    -   Marketplace management
-   Implemented admin-only:
    -   Delete operations
    -   Edit/update operations
    -   Content moderation functionality

This established a clearer permission hierarchy between normal users and administrators.

* * * * *

4\. Final API Structure & Optimization
======================================

### *(API-basic-Structure-v2-final)*
<img width="13762" height="17268" alt="4 API-basic-Structure-0504-v2-final" src="https://github.com/user-attachments/assets/de28c2ae-bd20-4d9d-a7ae-c87052ab843e" />



Core Tasks
----------

Finalized the overall routing structure and standardized endpoint naming conventions.

Key Improvements
----------------

### RESTful API Refinement

Improved endpoint consistency and readability by organizing routes around resource-oriented structures.

Examples:

-   Optimized `/me` sub-routes
-   Refined marketplace and material management paths

### Scalability Enhancement

Designed the architecture for future extensibility.

New domains can now be added simply by:

1.  Creating a new router module
2.  Registering it inside `api.js`

This minimized coupling and maximized scalability for future development.

* * * * *

Final Outcome
=============

The API architecture evolved into a:

-   Modular
-   Maintainable
-   Secure
-   RESTful
-   Scalable

backend structure suitable for collaborative full-stack development and future feature expansion.!
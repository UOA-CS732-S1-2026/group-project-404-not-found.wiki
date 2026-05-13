# Database Development

## Overview

This page describes the development process of the database system throughout the project. The database structure evolved from an initial schema design into a fully integrated MongoDB backend system connected with frontend and backend APIs.

---

# 1. Initial Database Design

The database structure was designed to support the core platform features, including user management, course materials, marketplace functionality, and the points system.

## Core Tasks

- Designed the initial database schema and overall database structure
- Planned the core collections and relationships for the platform
- Designed collections for:
  - users
  - courses
  - materials
  - marketplaceitems
  - creditlogs
  - unlockedmaterials
- Discussed admin/user role structure and points system logic
- Prepared the database structure for future frontend/backend integration


<img width="2220" height="2286" alt="exported_image (2)" src="https://github.com/user-attachments/assets/067972c9-30c2-41b6-b846-bb2ab186972f" />

---
# 2. Temporary DAO/Mock Data Development Phase

Before MongoDB integration, the frontend and backend teams temporarily used DAO/mock data structures for frontend/backend testing and API connection verification. The database design later needed to align with these temporary structures during MongoDB migration.

## Core Tasks

- Coordinated database structure with existing DAO/mock data logic
- Reviewed compatibility between MongoDB schema and temporary mock data structures
- Supported the transition from DAO-based storage to MongoDB integration
- Helped prepare later API migration and database operations

---

# 3. MongoDB Integration

After frontend/backend API testing was completed, MongoDB was integrated into the backend system to replace the temporary DAO/mock-data structure.

## Core Tasks

- Integrated MongoDB and Mongoose into the backend system
- Implemented MongoDB/Mongoose schemas for users, courses, materials, marketplaceitems, creditlogs, and unlockedmaterials
- Replaced old DAO/mock-data queries with MongoDB/Mongoose query methods
- Updated create, delete, and query APIs to support database operations
- Adjusted backend API files under:
  - backend/routes/api/
- Supported environment configuration using:
  - backend/.env
  - frontend/.env
  - MONGODB_URI

---

# 4. Database Testing and Compatibility Debugging

After MongoDB integration was completed, testing was performed across frontend, backend, and database interactions to identify compatibility and migration issues.

## Testing and Feedback

- Tested frontend/backend/database integration after MongoDB migration
- Verified database read/write operations and collection behavior
- Identified compatibility issues caused by id → _id migration
- Tested course detail pages, marketplace detail pages, and material approval APIs
- Found compatibility issues between old DAO logic and MongoDB structures
- Assisted with debugging and compatibility testing across frontend and backend
- Provided testing feedback and integration support for teammates

---

# 5. Final Integration and Compatibility Adjustment

After testing feedback was provided, the frontend and backend teams adjusted their implementations to improve compatibility with the MongoDB structure and updated API responses.

## Final Results

- Fixed compatibility issues related to id → _id migration
- Improved frontend/backend compatibility with MongoDB data structures
- Updated affected detail pages and API integrations
- Re-tested core platform functions after integration adjustments
- Verified successful database connections and normal frontend/backend operations
- Confirmed that major platform features could correctly interact with the database
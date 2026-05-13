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

---

# 2. DAO-based Temporary Development Stage

## Core Tasks

- Coordinated database structure with existing DAO/mock data logic
- Reviewed compatibility between MongoDB schema and temporary mock data structures
- Supported the transition from DAO-based storage to MongoDB integration
- Helped prepare later API migration and database operations

---

# 3. MongoDB Integration

## Core Tasks

- Integrated MongoDB and Mongoose into the backend system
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

## Testing and Feedback

- Tested frontend/backend/database integration after MongoDB migration
- Verified database read/write operations and collection behavior
- Identified compatibility issues caused by id → _id migration
- Tested course detail pages, marketplace detail pages, and material approval APIs
- Found compatibility issues between old DAO logic and MongoDB structures
- Assisted with debugging and compatibility testing across frontend and backend
- Provided testing feedback and integration support for teammates
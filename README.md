# Fintech Loan Mobile App — Solution Design

**Technical Assessment — Solution Analyst**  
**Author:** Resky Nurseptiadi

## Project Overview

This project presents a solution design for a fintech mobile loan application. It covers the system architecture, user journey, database structure, API specifications, screen behavior, and testing scenarios.

The main goal is to provide a clear and scalable design that supports the loan application process from user registration to loan approval and monthly billing.

## Documentation

| No. | Document | Description |
|---|---|---|
| 1 | Business Requirements | Business scope and functional requirements |
| 2 | Solution Architecture | High-level system architecture |
| 3 | Screen Flow | Application navigation and user journey |
| 4 | Database Design / ERD | Database entities and relationships |
| 5 | API Specification | API endpoints, requests, and responses |
| 6 | Screen Behavior | Screen interactions and validation |
| 7 | Test Scenarios | Functional test cases and expected results |

## Technical Diagrams

- System Architecture
- Screen Flow Diagram
- Entity Relationship Diagram (ERD)
- Loan Application Sequence Diagram
- Loan Lifecycle State Machine
- API Eligibility Flow
- Dashboard and Loan Application Behavior

## Key Business Rules

- Maximum loan amount: IDR 12,000,000.
- Maximum loan tenor: 12 months.
- Users cannot submit a new loan application while another application is being processed.
- Users cannot apply for another loan while an existing loan remains unpaid.
- Approved or rejected applications are communicated through email and registered phone number.

## Technology & Design Approach

- RESTful API
- PostgreSQL
- Mobile Application (Android / iOS)
- Secure Authentication
- Modular Monolith Architecture
- Asynchronous Notification Processing

## Notes

This repository contains a proposed solution design for technical assessment purposes. Additional implementation details and integrations are documented as design assumptions where applicable.

---

**Prepared by Resky Nurseptiadi**

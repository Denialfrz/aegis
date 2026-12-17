
# AEGIS Architecture Decisions

## ADR-001: Architecture Style

Status: Accepted

Decision:
AEGIS will use a modular monolith architecture.

Reason:
The project is initially developed by one person.
A modular monolith provides clear boundaries without
the operational complexity of microservices.

## ADR-002: Backend Technology

Status: Accepted

Decision:
Use Go with Chi Router.

Reason:
Go provides a simple, efficient backend runtime
and is suitable for a maintainable REST API.

## ADR-003: Database

Status: Accepted

Decision:
Use PostgreSQL.

Reason:
PostgreSQL provides relational integrity,
transactions, and reliable persistent storage.

## ADR-004: Frontend

Status: Accepted

Decision:
Use React, TypeScript, and Vite.

Reason:
This stack supports a responsive web application
and future PWA development.

## ADR-005: Development Strategy

Status: Accepted

Decision:
Develop locally before self-hosted deployment.

Reason:
Local development reduces deployment complexity
while the application architecture is still evolving.

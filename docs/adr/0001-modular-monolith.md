# ADR-001: Start with a modular monolith

Status: Accepted for initial scope

## Context
Financial correctness and learning are more important than premature distribution.

## Decision
Use Java 21, Spring Boot, Maven and PostgreSQL. Separate customer, account, ledger and payment modules with explicit interfaces. Keep domain logic independent of HTTP and persistence. Use local ACID transactions for ledger posting.

## Alternatives
Microservices increase operational complexity and distributed consistency risks. A single unstructured application weakens boundaries.

## Consequences
Simpler deployment and atomic operations; enforce module boundaries through tests. Revisit when measurable scaling or ownership requirements arise.

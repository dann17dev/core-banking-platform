# Core Banking Platform

Production-inspired educational banking platform focused on financial integrity, security and software architecture.

**Status:** Sprint 00 — foundation; no banking functionality implemented yet.

## Scope
Customer and account management, exact monetary arithmetic, double-entry ledger, atomic transfers, idempotency, audit and reconciliation. All data and money are fictional; no real payment network integration.

## Architecture
Start with a modular monolith using Java 21, Spring Boot, Maven and PostgreSQL. Angular/TypeScript, Python services, Redis, Kafka and cloud infrastructure are planned only when justified by requirements.

## Development workflow
Issue → feature branch → implementation → automated tests → pull request → review. See [architecture decision](docs/adr/0001-modular-monolith.md) and [backlog](docs/backlog.md).

## Learning objectives
Explain design decisions, reproduce failures, write tests and implement core features independently. This is not production-ready banking software.

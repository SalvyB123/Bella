# Bella

Bella is a production-grade AI SaaS platform designed to support small businesses with booking awareness, customer communication, and operational clarity.

## Project Objective

Bella exists to demonstrate end-to-end ownership and delivery of a production-grade AI SaaS product, at a standard credible for senior AI Product, AI Delivery, or AI Platform roles.

This is not a demo or prototype.
Every decision prioritises delivery credibility, trust, and explainability.

## Current Status

**Phase:** Phase 1 – Foundation & Setup  
**Scope:** Infrastructure only  
**Status:** In progress

Phase 1 focuses exclusively on:
- Repository structure
- Deployment baseline
- Authentication
- Multi-tenancy foundations
- Logging and traceability

No product logic or AI features are implemented in this phase.

## Explicitly Out of Scope (Phase 1)

The following are intentionally not implemented in Phase 1:

- AI assistant logic
- Booking logic
- Calendar integrations
- Business rules
- Dashboards beyond placeholders
- Preferences or settings
- Any customer-facing automation

Any functionality beyond infrastructure is deferred to later phases.

## Repository Structure

- `apps/web` – Frontend application (Next.js)
- `apps/api` – Backend API and service layer
- `packages/shared` – Shared types and contracts

This monorepo structure is chosen to reduce early friction and support shared contracts between frontend and backend.
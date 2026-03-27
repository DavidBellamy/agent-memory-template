---
name: Acme Dashboard
description: Example project reference -- replace with your own project context
type: reference
---

This is an example reference file showing the pattern. Replace it with context about your actual project, or delete it and create your own.

## What This Project Is

Acme Dashboard is a React + Node.js internal analytics dashboard. The team ships weekly to production on AWS.

## Key Repos
- `acme/dashboard` -- React frontend (Next.js 14, Tailwind)
- `acme/api` -- Node.js backend (Express, PostgreSQL)
- `acme/infrastructure` -- Terraform configs for AWS

## Team
- Alice (tech lead, frontend architecture)
- Bob (backend, API design)
- Carol (DevOps, infrastructure)

## Conventions
- PRs require 1 approval before merge
- Branch naming: `feature/TICKET-123-description`
- All API endpoints documented in OpenAPI spec at `acme/api/docs/openapi.yaml`

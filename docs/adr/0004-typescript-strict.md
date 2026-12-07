# ADR-0004: TypeScript Strict Mode

Status: Accepted

## Context

The project uses TypeScript for its application and game logic. Strict type checking helps catch
invalid states and mistakes during development.

## Decision

TypeScript strict mode is enabled for the project.

## Consequences

Type definitions and implementations must satisfy strict compiler checks. This improves reliability
but may require additional type annotations where types cannot be inferred.

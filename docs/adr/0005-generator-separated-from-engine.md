# ADR-0005: Puzzle Generator Separated from Engine

Status: Accepted

## Context

The puzzle generator and game engine have different responsibilities and may evolve independently.
The engine provides reusable game logic, while the generator creates and evaluates puzzles.

## Decision

The puzzle generator is kept separate from the game engine and uses the engine's solver to validate
generated puzzles.

## Consequences

Generator changes can evolve independently without adding generation-specific responsibilities to
the engine. Generated puzzles continue to rely on the engine's rules and validation.

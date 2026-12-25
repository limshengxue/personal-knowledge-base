# Software Architecture

## Overview

Software architecture organizes responsibilities, dependencies, abstractions, and boundaries so a system can evolve without unnecessary coupling. This topic map connects design principles with the practical mechanisms used to structure applications.

## Core Design Principles

- [[Single Responsibility Principle]]
- [[Open Closed Principle]]
- [[Liskov Substitution Principle]]
- [[Interface Segregation Principle]]
- [[Dependency Inversion Principle]]
- [[DRY Principle]]
- [[KISS Principle]]
- [[YAGNI Principle]]
- [[Law of Demeter]]

## Dependencies and Control

- [[Dependency Injection]]
- [[Inversion of Control]]
- [[Cohesion and Coupling]]

## Abstraction and Composition

- [[Encapsulation]]
- [[Interfaces vs Abstract Classes]]
- [[Composition over Inheritance]]

## Domain Design

- [[Anemic vs Rich Domain Models]]

## Data System Qualities

- [[Reliability and Fault Tolerance]]
- [[Write-Ahead Logging (WAL)]] — recoverable storage changes.
- [[Durable Workflow Execution and Deterministic Replay]] — persisted orchestration and recovery.
- [[Idempotency]] — safe retries and duplicate effects.
- [[Scalability and Load]]
- [[Response Time and Tail Latency]]
- [[Overload and Retry Storms]]
- [[Operability]]
- [[Evolvability]]
- [[Separation of Storage and Compute]]

## API Communication and Contracts

- [[REST, RPC and gRPC]]
- [[Interface Definition Languages]]
- [[GraphQL]]

## Framework Applications

- [[FastAPI Dependency Injection]]
- [[Spring Dependency Injection]]

## Related Topics

- [[3 - Tags/fastapi|fastapi]]
- [[3 - Tags/gen ai|gen ai]]

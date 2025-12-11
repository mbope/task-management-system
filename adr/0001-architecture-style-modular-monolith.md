# ADR 0001 - Architechture Style: Modular Monolith with Layered architecture over MVC

**Status:** Accepted    
**Date:** 2025-11-05    
**Supersedes:** None    
**Context:**  
We are developing a Task Management System where each user can manage their own tasks.  
The architecture should support SOLID principles, be highly maintainable, and easy to scale later.  
The classic MVC (Model-View-Controller) pattern is suitable for simple web applications, but insufficient for complex 
business logic with multiple data sources and integrations.

Several options wre considered
- A pure monolith
- Modular monolith
- Microservices
- Serverless split services

Problems with pure MVC:
- Business logic mixed with controller logic
- Difficult testability
- Code reuse made more difficult
- No clear separation of concerns

**Decision:**   
We choose a **modular monolith** structured according to **3-layer architecture**:  
1. **Presentation Layer** (Controller)
2. **Application Layer** (Service)
3. **Data Access Layer** (Repository)

## Alternatives Considered

1. **Hexagonal Architecture (Ports & Adapters)**:

- Too complex for initial implementation
- Requires more boilerplate code

2. **Clean Architecture**:

- Strong decoupling, but high overhead
- Over-engineering for v1.0

3. **Microservices**:

- Too early for this project
- Operational complexity too high

## Consequences
### Positive
- **Clear Separation**: Each layer has defined responsibilities
- **Easy Testability**: Services can be tested in isolation
- **Reusability**: Repository layer is interchangeable (e.g., DB vs. API)
- **Scalability**: Layers can be scaled independently
- **Onboarding**: Developers can get up to speed more quickly

### Negative
- **More Boilerplate**: ~30% more code compared to MVC
- **Performance Overhead**: Layer transitions have minimal latency
- **Learning Curve**: New developers need to understand the architecture

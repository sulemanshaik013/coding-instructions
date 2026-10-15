# Git Commit Message & Workflow Guidelines

## 1. Commit Message Format

Use the following format for every commit:

```text
<type>: <short summary> - <scope>

What:
- What changed

Why:
- Why it was needed

Impact (optional):
- What it affects
```

### Common Commit Types

| Type | Purpose |
| --- | --- |
| `feat` | Introduce a new feature |
| `fix` | Fix a bug or incorrect behavior |
| `debug` | Investigate and diagnose an issue |
| `refactor` | Improve code structure without changing behavior |
| `test` | Add or modify tests |
| `chore` | Project setup, configuration, and maintenance |
| `infra` | Infrastructure and shared technical concerns |

### Examples

```bash
git commit -m "chore: initialize spring boot project"
git commit -m "feat: add User entity"
git commit -m "feat: add global exception handler for user errors"
```

## 2. Core Development Pattern

Always follow this order when developing a feature.

| Order | Type | Responsibility |
| --- | --- | --- |
| 1 | `feat` | Define contracts - `module-contract` |
| 2 | `feat` | Implement contracts - `module-provider` |
| 3 | `feat` | Expose endpoints - `module-api` |
| 4 | `fix` | Refine behavior across contract and provider |
| 5 | `feat` / `infra` | Handle cross-cutting concerns |
| 6 | `test` | Validate module behavior |
| 7 | `refactor` | Clean up module code |

### Development Flow

```text
Contract
   ↓
Provider / Implementation
   ↓
API / Exposure
   ↓
Behavior Refinement
   ↓
Cross-Cutting Concerns
   ↓
Testing
   ↓
Refactoring
```

The goal is to maintain a commit history that reflects the evolution of the feature.

## 3. Provider Commits (Implementation Layer)

The provider layer defines how the functionality works.

Focus on implementing business logic, persistence, and integrations.

### Example: Service Implementation

```bash
feat: implement order service logic
```

What:
- Implemented `OrderService` using the repository layer.
- Added order creation and retrieval logic.

Why:
- To provide the business logic required by the order module.

### Example: Database Provider

```bash
feat: implement order repository using JPA
```

What:
- Added JPA-based repository for order persistence.
- Mapped the entity to the database schema.

Why:
- To support persistent storage and retrieval of orders.

## 4. API Layer Commits

The API layer exposes functionality to external consumers.

Focus on REST controllers, endpoints, request handling, and response handling.

### Example

```bash
feat: expose order endpoints
```

What:
- Added REST controller for order operations.
- Implemented order creation and retrieval endpoints.

Why:
- To make order functionality accessible through the REST API.

## 5. Fix Commits (Important)

One fix commit should address the issue across all affected layers.

When fixing a bug, update the contract, provider, and API layers together when necessary.

### Example

```bash
fix: handle missing order scenario
```

What:
- Updated the service contract and implementation to handle missing orders.
- Introduced `OrderNotFoundException`.
- Updated API error handling for missing orders.

Why:
- To handle missing orders consistently.
- To prevent unexpected runtime failures.

### Avoid Splitting One Fix Across Multiple Commits

Avoid
```text
fix: add null check
fix: update order service
fix: update order controller
```

Prefer
```text
fix: handle missing order scenario
```

Keep related changes together when they address the same underlying issue.

## 6. Cross-Cutting Commits

Cross-cutting concerns introduce functionality shared across multiple modules.

Examples include:

- Global exception handling
- Logging
- Security configuration
- Common utilities
- Shared configurations

### Example

```bash
feat: add global exception handling
```

What:
- Introduced centralized exception handling using `@ControllerAdvice`.
- Standardized API error responses.

Why:
- To ensure consistent error handling across all API modules.

## 7. Test Commits

Test commits should validate behavior, not implementation details.

Focus on expected outcomes, edge cases, and failure scenarios.

### Example

```bash
test: validate order service and API behavior
```

What:
- Added tests for successful order creation.
- Added tests for order retrieval.
- Covered the order-not-found scenario.

Why:
- To validate expected behavior and prevent regressions.

## 8. Refactor Commits

Refactoring improves code quality without changing existing behavior.

Focus on:

- Improving readability.
- Simplifying logic.
- Improving method and variable naming.
- Removing unnecessary duplication.
- Improving code organization.

### Example

```bash
refactor: improve order service readability
```

What:
- Simplified service logic.
- Improved method naming.
- Removed unnecessary code duplication.

Why:
- To make the implementation easier to understand and maintain.

Impact:
- No functional or behavioral changes.

## 9. Complete Example: Clean Git History

A well-organized feature development history should look like this:

text

```text
refactor(order): improve service readability
test(order): validate order service and API behavior
feat(common): add global exception handling
fix(order): handle missing order scenario
feat(order-api): expose order endpoints
feat(order-provider): implement order service logic
feat(order-provider): implement order repository using JPA
feat(order-contract): add order request and response models
feat(order-contract): define order service contract
```

This history clearly communicates how the order feature was designed, implemented, exposed, refined, and validated.

## 10. What NOT to Do

### 1. Too Vague

Avoid
```bash
fix: bug fixed
```

Problem: Does not explain what was fixed.

### 2. Too Low-Level

Avoid
```bash
debug: added log
debug: removed log
```

Problem: Describes individual coding actions instead of meaningful development progress.

### 3. Mixed Responsibilities

Avoid
```bash
feat: added API + fixed bug + refactored code
```

Problem: Combines multiple unrelated intentions into one commit.

## 11. Golden Rules

1. One commit = One intent. Every commit should represent one meaningful change.
2. Contracts first, implementation next. Establish module boundaries before implementing functionality.
3. Fixes should be complete. Address the underlying issue across all affected layers.
4. History should tell a story. Someone reading the commits should understand how the system evolved.
5. If it's hard to describe, split the commit. Separate unrelated changes into meaningful commits.

## 12. Quick Copy-Paste Commit Templates

Use these as starting points for everyday development.

Project Setup
```bash
git commit -m "chore: initialize spring boot project"
```

Contract Layer
```bash
git commit -m "feat: define user service contract"
```

Provider Layer
```bash
git commit -m "feat: implement user service logic"
```

API Layer
```bash
git commit -m "feat: expose user endpoints"
```

Bug Fix
```bash
git commit -m "fix: handle missing user scenario"
```

Cross-Cutting Concerns
```bash
git commit -m "feat: add global exception handling"
```

Testing
```bash
git commit -m "test: validate user API behavior"
```

Refactoring
```bash
git commit -m "refactor: improve service readability"
```

## 13. Final Mental Model

The Git commit history should answer one important question:

> How did this feature come to life - from idea -> design -> implementation -> exposure -> stability?

Think of commits as a development timeline, not a record of every coding action.

Write commits that explain the evolution of your system, not just the changes being made.
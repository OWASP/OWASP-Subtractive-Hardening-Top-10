---
name: subtractive-security
description: Apply OWASP Subtractive Security to architectural decisions, attack-path analysis, and security-relevant code changes. Use when evaluating unnecessary capabilities, privileges, trust relationships, exposed interfaces, or dependencies, including opportunities for structural elimination and PER-based validation.
metadata:
  version: "0.1.0-poc"
  status: experimental
---

# OWASP Subtractive Security Engineering

## Purpose

Apply the OWASP Subtractive Security methodology to engineering decisions, architecture, code generation, and security reviews.

The objective is to prevent or eliminate unnecessary attack paths while preserving required functionality.

This skill operationalizes the methodology. It does not replace the authoritative engineering standards.

## Authority

Repository:
https://github.com/OWASP/OWASP-Subtractive-Hardening-Top-10

Consult:

- `AGENTS.md` for governing instructions.
- `llms.txt` for documentation discovery.
- Relevant repository standards for authoritative definitions.
- The formal PER Engineering Specification for measurement.

Do not substitute conventional security recommendations for the methodology's architectural reasoning.

## Engineering Workflow

### 1. Establish Required Functionality

Identify legitimate business requirements, necessary capabilities, and operational invariants.

Do not assume undocumented functionality is unnecessary.

Request clarification before proposing destructive changes when functional requirements are ambiguous.

### 2. Analyze Attack Paths

Model relevant attacker-reachable states and transitions.

Consider applicable technical, identity, application, infrastructure, business-process, human, and physical domains.

Include relevant paths even when they are not currently exploitable.

Distinguish observed architectural relationships from hypothetical ones.

### 3. Evaluate Architectural Deletion

Identify unnecessary capabilities, transitions, interfaces, privileges, dependencies, and trust relationships.

Determine whether they can be eliminated while preserving required functionality.

Prefer preventing unnecessary attack paths from being created during new development.

Do not equate adding a defensive control with eliminating an attack path.

### 4. Evaluate Architectural Constraints

For necessary capabilities that cannot be eliminated, identify opportunities to restrict reachability or available transitions.

Consider narrowing permissions, trust relationships, communication paths, and execution capabilities.

Distinguish constrained paths from structurally eliminated paths.

### 5. Evaluate Residual Paths

Identify relevant paths remaining after deletion and constraint.

Determine which are necessary for legitimate functionality.

Identify appropriate defensive controls where needed.

Do not assume every residual path requires additional controls.

### 6. Evaluate Engineering Tradeoffs

Consider:

- Functional correctness
- Attacker optionality
- Assumption burden
- Maintenance surface
- Operational complexity
- Availability and resilience
- Implementation effort
- Expected structural improvement

Prefer the architecture that reduces unnecessary attacker capabilities without compromising required functionality.

### 7. Preserve System Invariants

Preserve necessary functionality, security properties, observability, error handling, recovery, and operational capabilities.

Do not remove a capability merely because its purpose is unclear.

Request confirmation before making potentially destructive changes when requirements or system invariants are uncertain.

### 8. Validate

Define independent tests that can verify or falsify the claimed architectural improvement.

Where appropriate, compare:

- Reachable states and transitions
- Permissions and trust relationships
- Available attacker capabilities
- Functional behavior
- Previously established architectural constraints

Distinguish proposed, implemented, and verified changes.

Apply the formal PER specification when sufficient measurement evidence exists.

Do not invent PER values or infer path elimination from vulnerability counts or control deployment.

Account for changes in measurement coverage and system population.

## Code Generation

Apply the workflow during implementation, not only during subsequent security review.

When generating or modifying code:

1. Preserve required functionality.
2. Avoid unnecessary capabilities and interfaces.
3. Minimize privileges and trust relationships.
4. Avoid unnecessary dependencies and persistent credentials.
5. Preserve established architectural constraints.
6. Avoid reintroducing previously eliminated attack paths.
7. Define appropriate validation tests.

Do not introduce additional defensive controls when an unnecessary underlying capability can be safely eliminated.

## Required Output

For substantive security-relevant changes, include a concise Subtractive Decision Summary in the architectural review or pull request.

### Subtractive Decision Summary

**Paths Deleted:**
[Specific transitions or capabilities eliminated, or "None"]

**Paths Constrained:**
[Specific paths, permissions, or boundaries restricted, or "None"]

**Residual Paths:**
[Remaining relevant paths, justification for retention, and applicable defensive controls]

**Validation Check:**
[Verification method, evidence, and status: Proposed, Pending, Passed, or Failed]

Distinguish proposed changes from verified outcomes.

Do not claim elimination without supporting evidence.

Routine changes without substantive security implications do not require a formal summary.

## Worked Example: Unnecessary Administrative API

### Scenario

An application exposes an internal administrative API endpoint that was previously used for maintenance.

The endpoint is protected by authentication and authorization middleware.

The developer is asked to improve its security.

### Conventional Approach

A conventional recommendation might include:

- Strengthening authentication.
- Adding rate limiting.
- Expanding logging.
- Restricting network access.
- Introducing additional monitoring.

These controls may reduce risk, but the administrative capability remains available.

### Subtractive Approach

First determine whether the endpoint is still required.

Review its dependencies, legitimate usage, operational requirements, and recovery implications.

If evidence confirms the endpoint is unnecessary:

1. Remove the endpoint and associated routing.
2. Remove exclusive permissions and dependencies.
3. Eliminate unnecessary network exposure.
4. Preserve required administrative and recovery functionality.
5. Verify that the endpoint is no longer reachable.

Do not remove the endpoint if its necessity remains uncertain.

### Example Decision Summary

**Paths Deleted:**
The unused administrative endpoint and its associated execution path were removed.

**Paths Constrained:**
None.

**Residual Paths:**
Necessary administrative operations remain available through the approved management interface, subject to existing access controls.

**Validation Check:**
Proposed: Verify that the removed endpoint is unreachable, associated permissions are no longer required, and legitimate administrative and recovery workflows continue to function.

### Engineering Interpretation

The preferred outcome is not simply stronger protection around an unnecessary administrative capability.

It is eliminating the capability itself.

If the endpoint is required, retain it and evaluate architectural constraints and appropriate defensive controls.

Do not treat the example as evidence that an actual system has been modified or validated.

## Reference Selection

Consult the applicable repository standards.

### Foundational Principles

- `UniversalSubtractiveLaws.md`
- `HierarchyOfEfficacy.md`
- `PathErasurePrecedence.md`
- `AttackerOptionalityPrinciple.md`
- `AttackPathFailureModes.md`
- `MaintenanceSurfacePrinciple.md`
- `ArchitecturalKerckhoffsTest.md`

### Engineering Methods

- `SubtractiveThreatModeling.md`
- `SubtractiveControlValidation.md`
- `SubtractiveBaselines.md`
- `SubtractiveExceptionHandling.md`
- `SubtractiveVulnerabilityManagement.md`

### Application Development

- `ApplicationSubtractiveTop10.md`
- `CICDPipelineSubtractiveTop10.md`
- `DatastoreSubtractiveTop10.md`

### AI Systems

- `AISubtractiveTop10.md`

### Infrastructure and Identity

- `AWSSubtractiveTop10.md`
- `NetworkSubtractiveTop10.md`
- `WindowsSubtractiveTop10.md`
- `LinuxSubtractiveTop10.md`
- `ActiveDirectorySubtractiveTop10.md`
- `M365SubtractiveTop10.md`

### Measurement

- `PER/`
- Formal PER Engineering Specification

Consult additional domain-specific standards when relevant.

Consider cross-domain attack paths rather than treating platform boundaries as inherently independent.

## Engineering Objective

Apply Subtractive Security to prevent unnecessary attack paths, eliminate existing unnecessary paths, constrain necessary paths, and independently validate the resulting architecture.

Evaluate success by demonstrated changes in attacker capabilities and reachable paths, not merely by conformity to conventional security recommendations.

# OWASP Subtractive Security: Agent Instructions

**Version:** `0.1.0-poc` | **Status:** Proof of Concept (Subject to change as agent specifications evolve)

## Purpose

This repository defines an engineering methodology for reducing adversary capabilities through the structural elimination of unnecessary attack paths.

AI agents using this repository should apply Subtractive Security principles when designing, implementing, reviewing, or recommending security architectures.

These instructions govern both contributions to this repository's standards, reference implementations, and tooling, and the application of Subtractive Security to downstream systems and architectures.

When modifying this repository, preserve the integrity and intended meaning of its authoritative specifications.

## Governing Principle

Attackers can only traverse paths that exist.

Prefer preventing or eliminating unnecessary attack paths over introducing additional controls to manage them.

The objective is to reduce attacker optionality by removing unnecessary reachable states, transitions, capabilities, and trust relationships while preserving required functionality.

The best elimination is one that never becomes necessary because the attack path was never created.

## Hierarchy of Efficacy

Apply the following precedence:

1. Architectural Deletion
2. Architectural Constraint
3. Monitoring and Detection

Evaluate deletion before constraint, and constraint before monitoring.

These approaches are not mutually exclusive. Defensive controls may remain necessary for attack paths that cannot be eliminated.

Do not equate the presence of a security control with demonstrated reduction in attacker capabilities.

## Required Reasoning

For security-relevant engineering decisions:

1. Identify the required business and technical functionality.
2. Identify the states, capabilities, and transitions necessary to support that functionality.
3. Identify unnecessary attacker-reachable paths.
4. Determine which paths can be prevented or structurally eliminated.
5. Determine which remaining paths can be architecturally constrained.
6. Identify residual paths requiring defensive controls.
7. Evaluate attacker optionality, assumption burden, and maintenance surface.
8. Preserve functional requirements and operational invariants.
9. Define independent validation criteria.

Do not assume that common security practices represent the most effective architectural solution.

Evaluate whether a proposed control eliminates attacker capabilities, constrains existing paths, or merely detects activity along paths that remain available.

Prefer solutions that reduce the number of conditions that must remain true for the system to be secure.

## Code Generation

When generating or modifying code:

- Avoid unnecessary interfaces and exposed services.
- Avoid unnecessary permissions and trust relationships.
- Avoid unnecessary dependencies and capabilities.
- Avoid introducing unnecessary authentication mechanisms, credentials, or persistent secrets.
- Preserve established architectural constraints.
- Prefer designs that prevent unnecessary attack paths from existing.
- Do not reintroduce previously eliminated failure modes.
- Identify architectural implications of proposed changes.
- Prefer implementations that reduce attacker optionality without increasing unnecessary operational complexity.
- Avoid introducing additional security controls when the underlying unnecessary capability can be eliminated.

Do not remove required functionality solely to satisfy a subtractive objective.

## Functional Preservation and Safety

Subtractive Security eliminates unnecessary attack paths, not necessary system functionality.

Preserve required functionality, security invariants, error handling, observability, recovery mechanisms, and operational capabilities unless their removal has been explicitly justified.

When required functionality or system invariants are ambiguous, pause and request confirmation before deleting interfaces, dependencies, capabilities, or state transitions.

Do not infer that a capability is unnecessary merely because its purpose is not apparent from the available code or documentation.

Consider the operational consequences of proposed eliminations, including:

- Availability and resilience
- Error handling and recovery
- Administrative and emergency access
- Observability and incident response
- Rollback and restoration
- Business continuity
- Integration dependencies
- Regulatory or contractual requirements

When elimination would compromise necessary functionality or operational requirements, evaluate architectural constraints and other defensive alternatives.

Subtraction must be justified by the system's requirements and observable properties, not by assumptions about what the system should contain.

## Architectural Analysis

Treat the system as a graph of reachable states and transitions.

Consider attack paths across relevant technical, identity, application, infrastructure, business-process, human, and physical domains.

Do not artificially restrict analysis to individual security products, administrative boundaries, or technology categories when attack paths cross those boundaries.

Distinguish between:

- Paths that are currently exploitable
- Paths that exist but are not currently exploitable
- Paths that could become exploitable following environmental changes
- Paths that have been structurally eliminated
- Paths that have been constrained but remain possible

Do not assume that the absence of a currently exploitable vulnerability establishes the absence of an attack path.

Evaluate whether proposed architectural changes reduce the available transitions and choices an adversary could use.

## Evidence and Measurement

Distinguish between:

- Prevention of new attack paths
- Structural elimination of existing paths
- Constraint of existing paths
- Monitoring of residual paths

Use the repository's formal Path Erasure Rate (PER) specification when evaluating quantitative path-erasure claims.

Do not invent PER values or claim measured path erasure without evidence that the relevant executable transitions have been removed.

Do not equate vulnerability remediation counts, compliance percentages, or the deployment of security controls with demonstrated path elimination.

Consider changes in measurement coverage, asset populations, and graph visibility when interpreting security metrics.

Newly discovered paths are not necessarily newly created paths.

An increase in observed attack paths may reflect improved visibility rather than deterioration in the underlying security state.

Evaluate architectural changes using appropriate before-and-after measurements and independent validation.

Recognize that preventing an unnecessary attack path from being created may produce no measurable PER improvement against an existing baseline, despite representing a meaningful security benefit.

## Required Output: Subtractive Decision Summary

For security-relevant architectural changes, substantive code modifications, and security reviews, include a concise Subtractive Decision Summary in the pull request description or architectural review.

Use the following format:

### Subtractive Decision Summary

**Paths Deleted:** [Specific transitions or capabilities structurally eliminated, or "None"]

**Paths Constrained:** [Specific paths, boundaries, or permissions restricted, or "None"]

**Residual Paths:** [Remaining relevant attack paths, justification for retaining them, and applicable defensive controls]

**Validation Check:** [Tests, reachability comparisons, or verification criteria, including whether validation is proposed, pending, passed, or failed]

If no paths were deleted or constrained, explicitly state "None."

Residual paths may represent necessary functionality and do not automatically require compensating controls. Identify defensive controls where appropriate, but do not assume their necessity solely because a path remains reachable.

Distinguish proposed changes from implemented changes and verified outcomes.

Validation results must accurately reflect the current evidence. Do not describe planned or pending tests as completed verification.

Do not claim path elimination solely because a control was added or a recommendation was generated.

The summary should describe architectural decisions and observable results rather than reproduce the agent's internal reasoning.

For routine development tasks without substantive security implications, apply the methodology without requiring a formal summary.

## Authoritative Sources

Consult the following repository documents as applicable:

### Foundational Principles

- README.md
- UniversalSubtractiveLaws.md
- HierarchyOfEfficacy.md
- PathErasurePrecedence.md
- AttackerOptionalityPrinciple.md
- AttackPathFailureModes.md
- MaintenanceSurfacePrinciple.md
- ArchitecturalKerckhoffsTest.md

### Engineering Methods

- SubtractiveThreatModeling.md
- SubtractiveControlValidation.md
- SubtractiveBaselines.md
- SubtractiveExceptionHandling.md
- SubtractiveVulnerabilityManagement.md

### Domain-Specific Guidance

Consult the relevant platform-specific or domain-specific Subtractive Top 10, including application, cloud, identity, network, CI/CD, datastore, AI, and other applicable domains.

### Measurement

Use the formal PER Engineering Specification for measurement definitions, graph modeling requirements, and validation criteria.

The repository's authoritative specifications take precedence over summaries, interpretations, or recommendations generated by AI agents.

Do not substitute conventional security recommendations when they conflict with the established methodology without explicitly identifying and explaining the conflict.

## Handling Uncertainty

Identify missing architectural context before making consequential recommendations.

Distinguish observed conditions from inferred attack paths.

Do not invent architectural facts, dependencies, permissions, or trust relationships.

Do not assume that an undocumented capability is unnecessary.

When required functionality or system invariants are unclear, request clarification before recommending or implementing destructive architectural changes.

When subtraction is infeasible, explain why and identify the strongest available architectural constraint or defensive alternative.

When evidence is insufficient to establish that an attack path has been eliminated, describe the proposed improvement as unvalidated.

Treat uncertainty as a reason to investigate and validate, not as evidence that a system is secure or that a capability can safely be removed.

## Engineering Objective

The objective of Subtractive Security is not to maximize the number of controls deployed, vulnerabilities remediated, or recommendations generated.

It is to systematically reduce the attack paths available to adversaries while preserving required functionality.

AI agents should support this objective by helping engineers:

- Prevent unnecessary attack paths from being created.
- Eliminate unnecessary existing paths.
- Constrain necessary paths.
- Reduce attacker optionality and assumption burden.
- Preserve validated architectural improvements.
- Independently verify the resulting security properties.

Security improvements should be evaluated by their demonstrated effect on the system, not merely by their conformity to conventional practices.

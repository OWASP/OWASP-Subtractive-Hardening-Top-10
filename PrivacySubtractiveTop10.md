# OWASP Privacy Subtractive Hardening Top 10

**Document Version:** 1.0 
**Project:** OWASP Subtractive Hardening Top 10  
**Domain:** Privacy Engineering and Data Processing Architecture  
**Specification Alignment:** Universal Subtractive Security Laws and PER-1.0, where applicable  
**License:** Apache License 2.0

# Executive Summary

The OWASP Privacy Subtractive Hardening Top 10 defines an architectural approach to reducing privacy risk through the elimination of unnecessary data collection, observation, retention, processing, replication, access, trust and data-flow capabilities.

Traditional privacy programs frequently emphasize the governance of information after it has been collected. Access controls, retention policies, consent mechanisms, contractual restrictions and monitoring can reduce the likelihood of inappropriate information use. However, these mechanisms do not necessarily eliminate the architectural conditions that make such use possible.

Subtractive Privacy applies the engineering principles of Subtractive Security to privacy-related failure modes. Rather than relying primarily on controls that govern or monitor the use of personal information, the objective is to remove unnecessary capabilities that enable its collection, disclosure, correlation, inference, retention or misuse.

Information that does not exist cannot be disclosed. A processing capability that does not exist cannot be exercised. A trust relationship that does not exist cannot be leveraged to obtain information. A data transfer path that has been eliminated cannot be traversed.

Privacy exposure may arise from adversarial activity, accidental actions or the intended operation of a system. A system collecting unnecessary personal information may introduce privacy risk even when operating exactly as designed.

Consequently, privacy engineering must consider not only unauthorized access to information but also the necessity of the architectural capabilities that enable authorized information processing.

The objective of this standard is not to eliminate all information processing. Information processing may be necessary to satisfy legitimate business, security, safety, legal, regulatory and operational requirements.

The objective is to eliminate unnecessary privacy exposures and constrain those that must remain.

# Scope and Applicability

This standard applies across technical and nontechnical environments, including:

- Applications and software development.
- Cloud infrastructure and services.
- Identity and access management systems.
- Databases and data processing platforms.
- Artificial intelligence and machine learning systems.
- Endpoint and network security technologies.
- Security monitoring and telemetry infrastructure.
- Third-party services and integrations.
- Physical monitoring and surveillance systems.
- Organizational and business processes.

The standard is platform-agnostic and jurisdiction-agnostic. It does not establish legal interpretations, mandatory retention periods, consent requirements or lawful bases for processing.

Organizations must identify their applicable requirements before determining which capabilities are eligible for architectural deletion.

This standard complements, but does not replace, applicable privacy laws, regulatory requirements, privacy frameworks and organizational governance obligations.

# Privacy Exposure as an Architectural Property

Privacy exposure arises from the capabilities present within a system and the relationships between those capabilities.

A system may be represented as a graph:

```
G = (V, E)
```

Where:

- **V** represents entities such as individuals, identities, applications, devices, processes, services, data stores, models and information assets.
- **E** represents relationships such as collection, observation, processing, access, authorization, trust, delegation, correlation, replication and data transfer.

Privacy-relevant failure modes occur when available relationships permit transitions into undesirable states.

Examples include:

- Collection of unnecessary personal information.
- Disclosure of information to unintended recipients.
- Correlation of identities across unrelated contexts.
- Inference of sensitive personal attributes.
- Unauthorized access to retained information.
- Processing outside an intended purpose.
- Retention beyond a necessary lifetime.
- Reconstruction of individual behavior through excessive observation.

These outcomes may result from the traversal of a single edge or the composition of multiple relationships across systems and organizational boundaries.

Privacy exposure therefore cannot be adequately characterized solely by examining individual datasets, applications or processing activities in isolation.

Subtractive Privacy reduces exposure by eliminating unnecessary nodes, conductive edges and processing capabilities that enable undesirable privacy-related outcomes.

# Necessity and Eligibility for Subtraction

Not every capability that introduces privacy exposure is eligible for elimination.

Organizations may be required to collect, process, retain or disclose information to satisfy legitimate requirements. Examples include:

- Legally mandated record retention.
- Required financial and transactional records.
- Security audit logging.
- Incident investigation and evidence preservation.
- Legal holds.
- Statutory reporting obligations.
- Life safety and emergency response requirements.
- Information processing necessary to deliver a requested service.

The existence of such requirements does not eliminate the privacy exposure introduced by these capabilities. It establishes a constraint on the architectural changes that may be undertaken.

This distinction is consistent with the application of Subtractive Security to physical security. A legally required emergency exit introduces a potential pathway through a physical security boundary, but its removal would conflict with life safety requirements.

Similarly, legally required retention of personal information introduces privacy exposure, but eliminating the required information would conflict with the applicable retention obligation.

In both cases, the required capability is excluded from architectural deletion to the extent that its continued existence is necessary.

However, the surrounding architecture remains eligible for subtraction.

A requirement to retain information does not inherently require:

- Multiple copies of the information.
- Unrestricted administrative access.
- External transmission.
- Processing for unrelated purposes.
- Collection of additional information.
- Retention beyond the required lifetime.
- Unnecessary correlation with other datasets.

Organizations should distinguish between three properties:

**Exposure:** The privacy-relevant outcomes made possible by an architectural capability.

**Necessity:** The legitimate requirements that justify the continued existence of that capability.

**Eligibility:** The extent to which the capability can be eliminated without violating those requirements.

Existing architectural decisions, historical practices and vendor defaults do not, by themselves, establish necessity.

Exclusions from subtraction should be supported by documented requirements and reassessed when those requirements or the underlying architecture change.

# Relationship to the Universal Subtractive Security Laws

The Privacy Subtractive Hardening Top 10 represents a domain-specific application of the OWASP Universal Subtractive Security Laws.

The same architectural conditions that enable adversarial progression can also enable inappropriate collection, processing, disclosure and use of personal information.

| Universal Law | Privacy Engineering Application |
|---|---|
| U01: Adjacent Reachability & Lateral Conductive Edge Erasure | Eliminate unnecessary reachability between personal information processing environments. |
| U02: Static & Persistent Credential Elimination | Eliminate unnecessary persistent credentials and standing access to personal information. |
| U03: Cleartext & Unauthenticated Control Plane Extinction | Eliminate cleartext and unauthenticated pathways into privacy-sensitive systems. |
| U04: Unconstrained Egress & Exfiltration Path Erasure | Eliminate unnecessary information transfers, exports and external processing pathways. |
| U05: Management & Diagnostic Interface Surface Reduction | Eliminate unnecessary observation, inspection, diagnostic and administrative capabilities. |
| U06: Cross-Domain & Heterogeneous Trust Severing | Eliminate unnecessary trust and information-sharing relationships across processing domains. |
| U07: Execution Scope & Privilege Surface Pruning | Eliminate unnecessary information processing, collection and access capabilities. |
| U08: Implicit Trust & Transitive Delegation Elimination | Eliminate indirect information access through unnecessary delegation and inherited trust. |
| U09: Integrity & Boot-Chain Verification Enforcement | Preserve the integrity of architectural mechanisms enforcing privacy boundaries. |
| U10: Dynamic Protocol & Automatic Discovery Surface Deletion | Eliminate unnecessary discovery, enumeration and automatic exposure of information. |

Privacy-specific recommendations may instantiate multiple universal laws. The relationship between the privacy recommendations and the universal laws is not required to be one-to-one.

# The Subtractive Hierarchy of Efficacy

All recommendations within this standard follow the Subtractive Security Hierarchy of Efficacy.

## Tier 1: Architectural Deletion

Remove the unnecessary capability or privacy exposure pathway.

Examples include:

- Eliminating unnecessary personal information fields.
- Removing unnecessary data stores.
- Deleting unnecessary processing integrations.
- Eliminating standing access privileges.
- Removing unnecessary observation mechanisms.
- Eliminating unnecessary data transfer destinations.

Architectural deletion reduces the number of available privacy-relevant transitions and the assumptions necessary to prevent undesirable outcomes.

## Tier 2: Architectural Constraint

Where deletion is not feasible, constrain the remaining capability.

Examples include:

- Purpose-specific processing environments.
- Field-level and record-level access restrictions.
- Time-bound access.
- Restricted data granularity.
- Cryptographic protection.
- Destination allowlisting.
- Enforced retention limits.
- Integrity protection for privacy enforcement mechanisms.

Architectural constraints should reduce the scope of the required capability to the minimum necessary to satisfy legitimate requirements.

A constraint that deterministically eliminates a specific transition may constitute architectural deletion of that transition, even when the broader capability remains necessary.

## Tier 3: Monitoring and Detection

Monitor residual privacy exposures that cannot be deleted or sufficiently constrained.

Examples include:

- Monitoring for unauthorized information access.
- Detecting inappropriate exports.
- Identifying unexpected changes to privacy-enforcing configurations.
- Detecting deviations from authorized processing behavior.
- Monitoring third-party information transfers.

Monitoring should not become the primary mechanism for managing an exposure that can reasonably be eliminated through architectural change.

Monitoring itself introduces observation capabilities and may generate additional sensitive information. These capabilities must also be evaluated for subtraction.

**Architectural Deletion > Architectural Constraint > Monitoring**

# Direct and Indirect Privacy Subtraction

Privacy exposure can be reduced through both direct and indirect architectural subtraction.

## Direct Privacy Subtraction

Direct privacy subtraction eliminates capabilities that directly enable the collection, retention, processing, correlation, access or transfer of personal information.

Examples include:

- Removing unnecessary personal information fields from an application.
- Eliminating redundant data stores.
- Removing unnecessary third-party integrations.
- Eliminating persistent identifiers.
- Removing unnecessary information access privileges.

## Indirect Privacy Subtraction

Indirect privacy subtraction eliminates security exposures or other architectural conditions that create the need for privacy-invasive defensive capabilities.

Detection requires observation. Consequently, architectures that retain unnecessary attack paths may require additional monitoring, inspection and information collection to manage the associated security risks.

Eliminating those attack paths may reduce the need for such observation.

Examples include:

- Eliminating unnecessary network egress paths, thereby reducing the communications that require inspection.
- Eliminating workstation-to-workstation administrative connectivity, thereby reducing the need to detect lateral movement along those paths.
- Removing unnecessary software execution capabilities, thereby reducing dependence on behavioral observation of those execution mechanisms.
- Eliminating legacy authentication mechanisms and standing privileges, thereby reducing the need to compensate for those specific identity exposures through behavioral monitoring.

Indirect privacy benefits are not automatically realized through security improvements.

Organizations must validate that the targeted security exposures have been eliminated and reassess the associated observation, collection and retention requirements.

Telemetry that continues to satisfy other legitimate security, legal or operational requirements must be preserved.

# Selection Methodology

Entries included within this Top 10 are selected based on their architectural potential to:

- Eliminate unnecessary collection and observation capabilities.
- Reduce the amount of sensitive information present within a system.
- Reduce information persistence and replication.
- Reduce unnecessary processing and inference capabilities.
- Eliminate unnecessary information access and delegation pathways.
- Reduce cross-domain correlation and trust.
- Eliminate unnecessary information transfer pathways.
- Reduce reliance on privacy-invasive detective controls.
- Reduce the composability of privacy-relevant failure modes.
- Enable empirical validation of structural privacy improvements.

Recommendations are not ranked according to:

- Regulatory penalty amounts.
- Compliance checklist prevalence.
- Vendor capability claims.
- The volume of privacy alerts generated.
- The presence or absence of specific commercial technologies.
- Universal assumptions about the relative sensitivity of particular data categories.

The primary selection criterion is architectural impact through the elimination of unnecessary privacy-relevant capabilities and exposure pathways.

The Top 10 represents a curated set of high-impact subtraction opportunities. It is not an exhaustive inventory of privacy controls or a universal prioritization sequence.

Organizations should prioritize individual changes according to their architectural impact, applicable requirements, operational feasibility and validated exposure reduction.

# OWASP Privacy Subtractive Hardening Top 10

| ID | Title |
|---|---|
| P01 | Unnecessary Data Collection Elimination |
| P02 | Excessive Data Granularity & Identifiability Reduction |
| P03 | Unnecessary Data Persistence & Retention Erasure |
| P04 | Redundant Data Replication Elimination |
| P05 | Cross-Context Identity Linkage Severing |
| P06 | Unnecessary Data Processing & Inference Capability Removal |
| P07 | Persistent Data Access & Privilege Surface Pruning |
| P08 | Cross-Boundary Data Transfer & Trust Erasure |
| P09 | Unnecessary Observation & Telemetry Capability Elimination |
| P10 | Implicit Data Discovery & Exposure Surface Deletion |

# P01: Unnecessary Data Collection Elimination

## Description

Applications, devices, business processes and information services frequently collect information beyond what is necessary to satisfy their intended functions.

Unnecessary collection creates additional sensitive information assets and enables subsequent retention, processing, correlation, disclosure and misuse.

Controlling access to unnecessarily collected information does not eliminate the exposure introduced by its acquisition.

## Strategic Objective

Eliminate unnecessary information at the point of collection.

## Privacy Exposure Path Removed

Individual or information source → Unnecessary collection capability → Sensitive information asset

## Architectural Deletion Goal

Remove unnecessary collection fields, sensors, queries, permissions, acquisition interfaces and processing workflows.

## Implementation Examples

- Remove unnecessary personal information fields from registration forms.
- Eliminate collection of birth dates where age or eligibility confirmation is sufficient.
- Remove unnecessary location collection capabilities from applications and devices.
- Eliminate acquisition of complete identity documents when a verified attribute is sufficient.
- Remove unnecessary application permissions to contacts, microphones, cameras and location services.
- Eliminate ingestion of personal information that is not required by a business process.

## Architectural Constraints

Where collection remains necessary, restrict it to the required information elements, sources, circumstances and purposes.

## Empirical Validation

- Inspect application forms, API schemas and collection configurations.
- Generate representative transactions and inspect resulting network traffic.
- Examine downstream databases, event streams and telemetry for eliminated information.
- Verify that deprecated interfaces cannot reintroduce the removed collection capability.
- Confirm that remaining required functions continue to operate.

## Universal Law Alignment

U05, U07, U10

# P02: Excessive Data Granularity & Identifiability Reduction

## Description

Information may be necessary for a legitimate function while its original precision, resolution or identifiability is not.

Excessively granular information enables additional identification, tracking, reconstruction and inference capabilities.

## Strategic Objective

Eliminate unnecessary information precision and identifying attributes.

## Privacy Exposure Path Removed

Excessively granular information → Identification or reconstruction capability → Unnecessary individual-level exposure

## Architectural Deletion Goal

Prevent unnecessary identifying attributes and precision from being generated, collected or retained.

## Implementation Examples

- Collect age ranges instead of exact birth dates where sufficient.
- Use geographic regions instead of precise coordinates.
- Remove unnecessary timestamp precision.
- Replace individual-level analytics with aggregate statistics.
- Use purpose-specific tokens instead of broadly reusable personal identifiers.
- Remove unnecessary identifying metadata from documents, images and event records.
- Perform aggregation at the source and eliminate unnecessary transmission of the underlying raw information.

## Architectural Constraints

Where detailed information remains necessary, restrict its accessibility, processing scope and lifetime.

Tokenization, pseudonymization and aggregation should not be assumed to eliminate identifiability where reidentification or reconstruction pathways remain available.

## Empirical Validation

- Verify that eliminated attributes are absent from stored and transmitted information.
- Test whether higher-resolution information remains recoverable through alternate interfaces.
- Attempt authorized reidentification and reconstruction using realistically available auxiliary information.
- Evaluate whether combinations of retained attributes recreate the eliminated exposure.
- Confirm that the reduced information remains sufficient for the intended function.

## Universal Law Alignment

U05, U06, U07, U10

# P03: Unnecessary Data Persistence & Retention Erasure

## Description

Personal information frequently remains available beyond its necessary operational, legal or security lifetime.

Persistent information extends the period during which disclosure, misuse, inference and compromise can occur.

Retention policies alone do not eliminate this exposure unless the information actually becomes unavailable when its required lifetime ends.

## Strategic Objective

Eliminate unnecessary temporal persistence of personal information.

## Privacy Exposure Path Removed

Previously necessary information → Continued persistence → Future access or misuse

## Architectural Deletion Goal

Eliminate information and persistence mechanisms that are no longer necessary.

## Implementation Examples

- Remove unnecessary persistent storage from transient processing workflows.
- Eliminate indefinite retention defaults.
- Automatically expire information when applicable retention requirements end.
- Remove abandoned archives and obsolete data stores.
- Eliminate unnecessary historical versions.
- Implement cryptographic erasure where the architecture supports reliable elimination of all relevant decryption capabilities.
- Prevent deletion-required information from being unintentionally restored into active systems.

## Architectural Constraints

Where retention remains necessary, constrain its duration, accessibility, processing capabilities and distribution.

Legal holds, mandatory retention obligations and other legitimate preservation requirements must be respected.

## Empirical Validation

- Introduce representative test records with defined expiration periods.
- Verify their removal after expiration.
- Attempt retrieval through application interfaces, administrative interfaces, archives and recovery mechanisms.
- Validate applicable backup expiration and cryptographic erasure processes.
- Confirm that recovery workflows do not recreate information that should no longer be retained.

## Universal Law Alignment

U05, U07, U09

# P04: Redundant Data Replication Elimination

## Description

Personal information is frequently copied into secondary databases, reporting platforms, development environments, exports, caches, backups and other processing systems.

Each additional copy creates another information asset with independent access, retention, security and governance requirements.

Unnecessary replication expands both the privacy exposure surface and the maintenance surface of the organization.

## Strategic Objective

Eliminate unnecessary copies and replication pathways.

## Privacy Exposure Path Removed

Necessary information asset → Unnecessary replication mechanism → Secondary exposure surface

## Architectural Deletion Goal

Remove redundant information copies and the mechanisms that recreate them.

## Implementation Examples

- Eliminate unnecessary production data copies in development and testing environments.
- Replace production information used for testing with synthetic or appropriately minimized datasets.
- Remove unnecessary data warehouse ingestion pipelines.
- Eliminate redundant reporting databases and export destinations.
- Remove obsolete snapshots and uncontrolled local exports.
- Eliminate unnecessary persistent caches.
- Remove redundant synchronization mechanisms.

## Architectural Constraints

Where replication is necessary for resilience, performance or operational functionality, minimize the replicated information and restrict its accessibility and lifetime.

Required backups and disaster recovery capabilities must be preserved.

## Empirical Validation

- Map data stores and replication relationships.
- Introduce identifiable synthetic test records and determine where they propagate.
- Verify that eliminated replication destinations no longer receive the records.
- Confirm that obsolete copies are removed.
- Test synchronization, export, backup and recovery workflows for unintended recreation.

## Universal Law Alignment

U01, U04, U06, U07

# P05: Cross-Context Identity Linkage Severing

## Description

Persistent identifiers, shared identity stores, common correlation keys and cross-domain trust relationships can enable information collected for separate purposes to be combined.

Individually limited datasets may collectively reveal sensitive information when linked.

Privacy exposure therefore depends not only on the contents of each dataset but also on the relationships that enable their composition.

## Strategic Objective

Eliminate unnecessary cross-context identity correlation and information linkage.

## Privacy Exposure Path Removed

Information within context A → Unnecessary linkage capability → Combined information across contexts A and B

## Architectural Deletion Goal

Remove unnecessary identifiers, correlation keys, shared trust relationships and data-joining capabilities.

## Implementation Examples

- Replace globally reusable identifiers with context-specific identifiers.
- Eliminate unnecessary shared identity attributes between applications.
- Remove cross-purpose data warehouse joins.
- Eliminate tracking identifiers that persist across unrelated services.
- Remove unnecessary identity federation claims.
- Separate independently required information processing environments.
- Remove unnecessary correlation capabilities from security and analytics platforms.

## Architectural Constraints

Where identity linkage remains necessary, restrict it to explicitly required purposes, datasets and authorized processing environments.

## Empirical Validation

- Examine identifiers and correlation keys across processing domains.
- Attempt representative cross-context joins.
- Verify removal of unnecessary identity claims and shared identifiers.
- Test whether alternative attributes enable equivalent correlations.
- Assess residual reidentification and inference capabilities.

## Universal Law Alignment

U01, U06, U07, U08

# P06: Unnecessary Data Processing & Inference Capability Removal

## Description

Systems frequently retain general-purpose information processing capabilities that exceed their intended functionality.

These capabilities may enable secondary processing, profiling, attribute inference, model training or reconstruction of information that was not necessary for the original purpose.

Contractual and policy restrictions on such processing may reduce its likelihood but do not necessarily eliminate the underlying execution pathways.

## Strategic Objective

Eliminate unnecessary information processing and inference capabilities.

## Privacy Exposure Path Removed

Available information → Unnecessary processing capability → Unintended derived information or secondary use

## Architectural Deletion Goal

Remove unnecessary processing functions, workloads, integrations and execution pathways.

## Implementation Examples

- Eliminate unnecessary behavioral profiling capabilities.
- Remove unused analytics and enrichment integrations.
- Disable and remove unnecessary third-party model training data flows.
- Remove unnecessary sensitive attribute inference functions.
- Eliminate unnecessary access by general-purpose AI systems to personal information.
- Perform narrowly defined processing locally where centralized processing is unnecessary.
- Remove general-purpose query interfaces where predefined processing functions are sufficient.

## Architectural Constraints

Where processing remains necessary, restrict available operations, input information, execution privileges and output destinations.

Purpose-specific processing environments and narrowly scoped execution capabilities should be preferred over unrestricted processing governed exclusively by policy.

## Empirical Validation

- Identify the processing functions executable against relevant information.
- Attempt to invoke removed or prohibited processing operations.
- Inspect data flows into analytics, enrichment and model training environments.
- Examine whether alternative execution mechanisms recreate the removed capability.
- Verify that required processing functions remain operational.

## Universal Law Alignment

U04, U06, U07, U08, U09

# P07: Persistent Data Access & Privilege Surface Pruning

## Description

Standing privileges, persistent credentials, broad administrative roles and transitive delegation create continuing opportunities for access to personal information.

Exposure exists even when authorized identities are not actively exercising those privileges.

## Strategic Objective

Eliminate unnecessary information access paths and standing privileges.

## Privacy Exposure Path Removed

Identity or process → Unnecessary authentication or authorization relationship → Personal information asset

## Architectural Deletion Goal

Remove unnecessary credentials, privileges, identities, administrative interfaces and delegated access relationships.

## Implementation Examples

- Remove dormant accounts with access to personal information.
- Eliminate unused service account credentials and API tokens.
- Remove unnecessary database administrative privileges.
- Eliminate broad access permissions from applications and integrations.
- Remove unnecessary access by platform administrators to application-level personal information.
- Eliminate unnecessary transitive access through inherited groups and delegated permissions.
- Replace unnecessary standing privileges with appropriately scoped temporary access.

## Architectural Constraints

Where access is required, constrain it through least privilege, purpose-specific mediation, time-bound authorization and narrowly scoped processing permissions.

## Empirical Validation

- Enumerate effective privileges, including inherited and delegated permissions.
- Test access using identities whose privileges have been removed.
- Verify invalidation of obsolete credentials and tokens.
- Attempt access through alternate administrative interfaces.
- Confirm that privilege inheritance does not recreate eliminated pathways.

## Universal Law Alignment

U02, U03, U05, U07, U08

# P08: Cross-Boundary Data Transfer & Trust Erasure

## Description

Transfers of personal information across applications, organizational boundaries, vendors and processing environments introduce additional exposure surfaces and trust dependencies.

Each destination may introduce new storage, access, processing, replication and onward-transfer capabilities.

Governance of third-party information handling cannot substitute for eliminating transfers that are not necessary.

## Strategic Objective

Eliminate unnecessary cross-boundary information flows and trust relationships.

## Privacy Exposure Path Removed

Personal information asset → Unnecessary communication or trust relationship → External or secondary processing environment

## Architectural Deletion Goal

Remove unnecessary transfer destinations, export mechanisms, communication pathways and third-party dependencies.

## Implementation Examples

- Remove unnecessary third-party tracking and analytics services.
- Eliminate unused vendor telemetry destinations.
- Remove unnecessary external sharing and automatic forwarding capabilities.
- Eliminate unnecessary third-party application permissions.
- Remove unnecessary integrations that transmit personal information.
- Eliminate external processing where an existing local capability is sufficient.
- Remove unnecessary onward-transfer and synchronization mechanisms.

## Architectural Constraints

Where transfers remain necessary, restrict destinations, transmitted information elements, communication protocols and downstream processing capabilities.

## Empirical Validation

- Map actual information flows across processing boundaries.
- Inspect network traffic and application-level transfers.
- Verify removal of unnecessary integrations and associated credentials.
- Attempt representative transfers to eliminated destinations.
- Examine alternate export, forwarding and synchronization pathways.
- Validate that required transfers remain operational.

## Universal Law Alignment

U01, U03, U04, U06, U08

# P09: Unnecessary Observation & Telemetry Capability Elimination

## Description

Security, operational and business monitoring technologies may collect detailed information concerning individual behavior, communications, identities and information access.

These observation capabilities may provide legitimate operational or defensive benefits while also introducing privacy exposure.

The unnecessary attack paths and operational conditions that motivate monitoring should themselves be evaluated as opportunities for subtraction.

## Strategic Objective

Eliminate unnecessary observation capabilities and reduce the architectural conditions that create demand for privacy-invasive monitoring.

## Privacy Exposure Path Removed

Individual activity → Unnecessary observation mechanism → Sensitive telemetry asset → Subsequent access, correlation or misuse

## Architectural Deletion Goal

Remove unnecessary monitoring capabilities, telemetry sources and observation privileges while preserving required security and operational functionality.

Where possible, eliminate the underlying exposures that create the need for observation.

## Implementation Examples

- Remove unnecessary user activity monitoring agents.
- Eliminate unnecessary collection of command-line content, file contents or communication payloads.
- Remove redundant security and operational telemetry feeds.
- Eliminate unnecessary TLS inspection capabilities and their associated privileged access.
- Remove unnecessary physical observation systems.
- Eliminate unnecessary lateral movement paths and reassess the monitoring associated with those paths.
- Eliminate unnecessary egress capabilities and reassess associated content inspection requirements.
- Eliminate unnecessary software execution pathways and reassess behavioral monitoring requirements specific to those pathways.

## Architectural Constraints

Where observation remains necessary, constrain the information observed, collection granularity, observation scope, retention period and processing destinations.

Prefer localized processing, narrowly scoped event generation and minimized telemetry where sufficient.

Required audit logging, incident response capabilities, legal obligations and residual security monitoring must be preserved.

## Empirical Validation

- Inventory observation capabilities and the exposures or requirements they address.
- Empirically validate the elimination of underlying security attack paths before reducing associated detection capabilities.
- Generate representative security and operational events.
- Verify that unnecessary information is no longer collected or transmitted.
- Confirm that required events remain observable.
- Test retained monitoring against residual attack paths.
- Verify removal of obsolete monitoring permissions, credentials and privileged interfaces.

## Universal Law Alignment

U01, U04, U05, U06, U07

# P10: Implicit Data Discovery & Exposure Surface Deletion

## Description

Personal information may become discoverable through automatic enumeration, indexing, metadata exposure, diagnostic interfaces, public references and default sharing mechanisms.

Such exposure may enable identification, correlation, reconnaissance or subsequent access even when the underlying information is subject to separate access controls.

## Strategic Objective

Eliminate unnecessary automatic information discovery and exposure pathways.

## Privacy Exposure Path Removed

Discovering entity → Unnecessary enumeration or discovery capability → Personal information or privacy-relevant metadata

## Architectural Deletion Goal

Remove unnecessary discovery services, indexes, enumeration interfaces and information publication mechanisms.

## Implementation Examples

- Eliminate unnecessary public directory enumeration.
- Remove personal information from unintended search indexes.
- Eliminate unnecessary automatic contact discovery.
- Remove unnecessary document metadata publication.
- Eliminate unnecessary directory listings and object enumeration capabilities.
- Remove obsolete diagnostic endpoints exposing personal information.
- Eliminate unnecessary public profile attributes and automatic information sharing defaults.
- Remove application interfaces that expose the existence of protected records to unnecessary audiences.

## Architectural Constraints

Where discovery remains necessary, restrict discoverable information to authorized identities, contexts and required attributes.

## Empirical Validation

- Attempt information discovery from unauthenticated and minimally privileged contexts.
- Test search, directory, diagnostic and enumeration interfaces.
- Inspect metadata and indexing pipelines.
- Verify removal of unnecessary externally visible attributes.
- Test whether alternate discovery mechanisms recreate the exposure.

## Universal Law Alignment

U03, U05, U06, U08, U10

# Relationship to PER-1.0

The Path Erasure Rate Engineering Standard provides a quantitative methodology for measuring structural attack-path reduction.

```
PER = |P_erased| / |P_eligible|
```

Where:

- **P_eligible** represents valid, actionable attack paths identified within scope that are eligible for architectural elimination.
- **P_erased** represents the subset of those paths rendered non-traversable through architectural deletion.

Many privacy-related exposure pathways are also attack paths. Unauthorized information access, credential-based disclosure, lateral movement into data processing environments and exfiltration represent examples where PER can be applied using its existing engineering definitions.

Required functionality that cannot be eliminated without violating legitimate legal, safety or operational requirements must be considered when determining path eligibility.

However, the existence of a required capability does not automatically exclude all attack paths associated with that capability.

For example, a requirement to retain personal information may make its continued storage ineligible for deletion. Unnecessary authentication, processing, administrative and information transfer pathways into and out of that storage environment may remain eligible.

Privacy engineering also encompasses undesirable outcomes that may arise from authorized system operation, including unnecessary collection, excessive retention and inappropriate information correlation.

Where these outcomes can be represented and evaluated consistently with the PER-1.0 specification, structural path reduction may be measured using its established methodology.

Where the existing specification does not apply, organizations should use complementary empirical measures appropriate to the privacy exposure being reduced.

Such measures may include:

- Personal information fields eliminated.
- Unnecessary information copies removed.
- Retention duration reduced.
- Processing functions eliminated.
- Standing access relationships removed.
- External transfer destinations eliminated.
- Observation sources discontinued.
- Identifying or correlation attributes eliminated.

These measurements should not be represented as PER unless they satisfy the definitions, scope and validation requirements of PER-1.0.

The purpose of measurement is to demonstrate actual architectural improvement rather than the presence of additional privacy controls.

# Empirical Validation Requirements

A claimed privacy improvement should be supported by evidence that the intended capability has been eliminated or constrained.

The existence of a configuration setting, privacy policy, contractual restriction or vendor assurance does not independently establish that the targeted exposure pathway has been removed.

Validation should include, where applicable:

1. Identification of the privacy-relevant capability or exposure pathway.
2. Documentation of the pre-change architectural state.
3. Identification of applicable functional, legal, regulatory and safety requirements.
4. Implementation of architectural deletion or constraint.
5. Representative attempts to exercise the eliminated capability.
6. Examination of alternative, indirect and transitive pathways.
7. Verification that required functionality remains available.
8. Documentation of residual exposure.
9. Revalidation following material architectural or configuration changes.

For information elimination, validation should consider the complete relevant information lifecycle, including acquisition, processing, transmission, caching, storage, replication, backup, restoration and derived information.

For capability elimination, validation should establish that alternate interfaces, delegated permissions and residual execution mechanisms do not recreate the targeted exposure.

Validation activities should use synthetic or otherwise appropriately minimized information wherever feasible to avoid introducing unnecessary privacy exposure through the validation process itself.

# Exception Handling

Architectural deletion may be infeasible because of legitimate functional, legal, regulatory, safety or operational requirements.

Such requirements must be distinguished from implementation inconvenience, historical architecture, vendor defaults and unverified assumptions.

Exceptions should document:

- The capability that must remain.
- The requirement preventing its deletion.
- The privacy exposure introduced by the capability.
- Available architectural constraints.
- Residual monitoring requirements.
- Dependencies preventing further subtraction.
- Conditions under which the exception may be reconsidered.

Exceptions should apply only to the necessary portion of the capability.

A requirement to preserve information does not automatically justify unrestricted access, additional copies, unrelated processing or unnecessary transfers.

# Maintenance Surface Reduction

Every retained information asset, processing capability, observation mechanism and trust relationship introduces ongoing maintenance obligations.

These may include:

- Access reviews.
- Retention enforcement.
- Security patching.
- Contractual oversight.
- Incident investigation.
- Data discovery and inventory.
- Privacy request fulfillment.
- Configuration management.
- Monitoring and audit activities.
- Third-party governance.

Eliminating unnecessary privacy-relevant capabilities can reduce both the underlying exposure and the administrative and technical work necessary to manage it.

This relationship is consistent with the Subtractive Security Maintenance Surface Principle.

Organizations should nevertheless validate that maintenance obligations have actually been reduced and have not simply been transferred to another system or processing environment.

# Continuous Architectural Improvement

Privacy subtraction is not a one-time compliance activity.

Changes in business requirements, application functionality, processing relationships, technology capabilities and regulatory obligations continuously alter the information processing graph.

Previously necessary capabilities may become unnecessary. Previously inseparable processing functions may become independently constrainable. New architectural mechanisms may enable the elimination of exposures that previously required continuous monitoring.

Organizations should establish a repeatable engineering cycle:

1. Identify privacy-relevant capabilities and exposure pathways.
2. Determine applicable requirements and subtraction eligibility.
3. Identify high-impact architectural deletion opportunities.
4. Constrain necessary residual capabilities.
5. Empirically validate the resulting architectural changes.
6. Reassess associated monitoring and governance requirements.
7. Measure structural exposure reduction.
8. Repeat as the system evolves.

The objective is continuous reduction of unnecessary privacy exposure, not merely achievement of a particular compliance score.

# Guiding Principle

Privacy risk cannot be eliminated solely by governing the use of information that continues to exist or by monitoring capabilities that remain available.

Where unnecessary information, processing capabilities and privacy exposure pathways can be removed, removal is preferred.

Where capabilities must remain, their scope should be constrained to satisfy legitimate requirements with the minimum necessary exposure.

Monitoring should address residual exposure rather than compensate indefinitely for architectural conditions that can be eliminated.

The most effective privacy control is often the elimination of the capability that makes the privacy failure possible.

**Privacy by deletion is preferable to privacy dependent on continued enforcement.**

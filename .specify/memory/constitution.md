# ResuMatch Constitution

## Core Principles

### I. Simplicity and Separation of Concerns
ResuMatch is a full-stack, agentic AI assistant that helps job seekers identify target jobs
and generate application artifacts. Implementations MUST use the simplest design that
meets the feature's requirements. Presentation, request handling, domain logic, and infrastructure
integration MUST have distinct responsibilities. New abstractions and dependencies MUST address
a documented need. Changes SHOULD extend existing components through their documented interfaces
when those interfaces already fit the requirement.

### II. Service Boundaries and Independent Scaling
The architecture MUST support independently deployable and scalable services. Each service
MUST have a defined responsibility, own its data and business rules, and expose documented
contracts for other services. Services MUST access another service's data through those
contracts. Proposals for a new service MUST identify its ownership boundary and explain the
deployment, scaling, or failure isolation need that justifies the split.

### III. Stateless and Secure APIs
API instances MUST be interchangeable across requests. Requests MUST carry the context
needed to process them or references to that context. Session and workflow state MUST live
outside the API process. The API MUST validate user input at the boundary against explicit
schemas and applicable size or format limits before business logic or task submission.
Invalid input MUST return a documented client error. Access to protected resources MUST be
authenticated and authorized before data is read or changed.

### IV. Asynchronous Task Processing
Long-running work, including job discovery and artifact generation, MUST run in workers
through an asynchronous task interface. Request handlers MUST submit work through that
interface so queue and worker infrastructure can change independently. Task submitters MUST
be able to retrieve status and outcomes. Workers MUST handle retries and duplicate deliveries
without repeating completed side effects.

### V. Thorough Documentation
All code MUST be thoroughly documented. Modules and interfaces MUST explain their
responsibilities and usage. Docstrings MUST cover inputs, outputs, side effects, and failure
behavior where applicable. Inline comments MUST explain the rationale for non-obvious business
rules and implementation choices. Changes MUST update affected code documentation, API and task
contracts, and operating instructions in the same change.

## Security and Operational Requirements

- Secrets MUST come from runtime configuration or a secret manager. Credentials and
  production key material MUST stay out of source control.
- Job-seeker data MUST be accessible only to authorized users and services. Logs and
  telemetry MUST exclude credentials and raw résumés or application artifacts.
- Service and worker telemetry MUST let operators trace a request through task execution
  and identify failures without including sensitive payloads.

## Development and Review Workflow

A change is substantial if its full intended scope meets any of these criteria:

- It adds or removes a user-facing capability, or changes the steps or outcome of an
  existing user workflow.
- It changes a service boundary, a public or inter-service contract, an external
  integration, or task execution guarantees such as retries or duplicate delivery.
- It changes authentication, authorization, or how sensitive data is collected, stored,
  shared, retained, or deleted, or requires migrating existing application data.
- It materially changes model or agent behavior, such as job selection, ranking, or the
  content of generated artifacts.
- It requires a coordinated rollout or rollback across services or a third-party integration.

Assess related changes together before proceeding from the specification to implementation
planning. Localized fixes that restore documented behavior, internal refactors that preserve
behavior, and presentation or documentation edits can proceed through routine review when
none of the criteria apply.

Substantial changes MUST receive explicit maintainer approval after specification, after
implementation planning, and after the first working end-to-end slice. If new information
makes a change substantial, pause and obtain any missing approvals for checkpoints already
reached, in order, before resuming work. Material changes to approved architecture, public
contracts, data handling, or model behavior MUST reopen the affected decision.

- Implementation plans MUST document affected service responsibilities, API and task
  contracts, data handling, and how changes will be verified. Consequential architecture
  decisions MUST be recorded in `docs/adr/` with the alternatives considered and the
  reasoning for the decision.
- Verification MUST cover affected behavior. For changes to request or task contracts,
  it MUST cover relevant failure paths such as invalid input, unauthorized access, or
  task retries. Reviewers MUST check that affected documentation matches the behavior.

## Governance

This constitution governs ResuMatch specifications, plans, implementation, and review.
[AGENTS.md](../../AGENTS.md) supplies repository workflow guidance within these requirements.

- Amendments MUST describe the proposed change, its rationale, its effect on existing work,
  and any migration needed. A project maintainer MUST approve the amendment before it takes
  effect.
- Constitution versions MUST follow semantic versioning. Increment the major version for
  incompatible governance changes or removal of a principle, the minor version for new or
  materially expanded requirements, and the patch version for wording or formatting changes
  that preserve meaning. Preserve the original ratification date and record the date of
  each amendment.
- Specifications, plans, and pull requests MUST be reviewed against the applicable principles.
  Any exception MUST record its rationale, scope, and resolution criteria and receive maintainer
  approval before implementation proceeds.

**Version**: 1.1.0 | **Ratified**: 2026-12-13 | **Last Amended**: 2026-12-16

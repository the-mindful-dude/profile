# Skills & Engineering Capabilities

My profile is that of a generalist software engineer: I work across application development, backend systems, development tooling, architecture, and product interfaces. I choose technologies and design boundaries according to the problem rather than treating one framework or layer as the limit of my work.

This inventory is grounded in the engineering work and system designs documented in the portfolio. It is not a proficiency-rating list; project-specific design work is identified separately from implemented engineering.

## Software Engineering and Architecture

- **Application architecture:** Modular design, separation of concerns, explicit component responsibilities, dependency boundaries, and maintainable application structure.
- **System design:** Translating product requirements into components, interfaces, contracts, data flows, lifecycle rules, and technical decisions.
- **Domain and application boundaries:** Organizing domain logic, use cases, infrastructure adapters, and delivery interfaces so that implementation details do not dominate core behaviour.
- **Contract-driven design:** Defining stable interfaces and schemas between services, SDKs, runtimes, clients, and independently developed modules.
- **Monorepo engineering:** Workspace organization, shared packages, build orchestration, public package boundaries, and cross-project consistency.
- **Technical problem-solving:** Breaking complex requirements into bounded responsibilities, evaluating trade-offs, and validating behaviour across system boundaries.

## Languages and Application Technologies

Technologies represented in the portfolio include:

- **TypeScript and JavaScript:** Application logic, SDKs, development tools, shared packages, web applications, CLI applications, schema-driven APIs, and integration layers.
- **Go:** CLI applications, backend services, runtime components, process integration, and execution tooling.
- **C# and .NET:** Backend application architecture, modular service boundaries, and cross-language platform integration.
- **React and Next.js:** Component-based interfaces, application composition, and web experiences.
- **Node.js:** Server-side TypeScript applications, CLI tooling, and developer-platform infrastructure.

Godot and GDScript also appear in the ZERO platform's game-runtime and creator-tooling architecture. That work is documented as platform and system design rather than evidence of a completed game implementation.

## Backend, Runtime, and Distributed Systems

- **Backend service design:** Application services, modular monolith boundaries, API layers, infrastructure adapters, and service responsibility separation.
- **Runtime and execution systems:** Capability dispatch, process boundaries, execution adapters, runtime lifecycle management, and controlled execution environments.
- **Workflow orchestration:** Multi-step execution, dependency ordering, state transitions, event delivery, approvals, retries, and recovery.
- **Durable state and scheduling:** Persisted workflow state, timers, resumable operations, deadlines, and consistency across interruptions.
- **Concurrency and coordination:** Independent work execution, controlled transitions, operation tracking, and coordination across runtime components.
- **Cross-language integration:** Language-neutral contracts and protocols that allow components implemented in different languages to interoperate.

## APIs, Contracts, and Data Modelling

- **API and interface design:** Explicit service boundaries, request and response contracts, SDK interfaces, and integration adapters.
- **Schema design and validation:** JSON Schema, Zod validation, typed manifests, configuration models, and versioned data contracts.
- **Protocol design:** Protobuf-based communication and language-independent runtime contracts.
- **Compatibility and versioning:** Semantic versioning, version constraints, compatibility checks, immutable artifacts, and controlled dependency resolution.
- **Event and state modelling:** Structured execution events, normalized transcripts, workflow plans, and explicit lifecycle descriptors.

## AI Integration and AI-Augmented Engineering

### AI integration in software

I work with AI as an application capability that must fit within defined software boundaries—not as an unrestricted source of authority.

- **LLM provider integration:** Integrating model providers through the Vercel AI SDK, including Google and OpenAI provider adapters.
- **Provider abstraction:** Keeping provider selection and model-specific integration separate from domain logic so the application workflow is not coupled to one provider.
- **Prompt and context construction:** Preparing relevant application or repository context, instructions, constraints, and expected output structures for model requests.
- **Structured generation:** Defining constrained output formats and validating model responses against schemas, including Zod-based workflow-plan validation.
- **Guarded AI workflows:** Separating model-generated recommendations from deterministic validation, authorization, execution, and post-operation verification.
- **Untrusted-input handling:** Treating repository content and other external context as data rather than trusted instructions to the model.
- **Human approval and control:** Keeping consequential operations behind explicit application policies and approval boundaries.

Gus is the clearest project example: its AI planner analyses repository changes and proposes a structured Git workflow, while application code validates the plan, evaluates policy, obtains approval when required, and performs Git operations through a controlled adapter. The model does not execute shell commands.

### AI-assisted engineering workflow

I also use AI coding agents within a structured development process:

- Define the task, expected outcome, constraints, and acceptance criteria.
- Provide relevant repository context and established architectural decisions.
- Decompose work into bounded responsibilities and coordinate specialised agents or work streams where appropriate.
- Keep module boundaries, interfaces, and dependency rules explicit.
- Review generated changes for correctness, consistency, security implications, and effects on surrounding modules.
- Validate the result with appropriate tests and other engineering checks before accepting and integrating it.

Engineering direction, design trade-offs, integration decisions, and responsibility for the final result remain human-owned. AI assistance does not replace code review, testing, or engineering accountability.

## Frontend Engineering and Design Systems

- **React application development:** Component composition, reusable interface patterns, application state, and separation between presentation and behaviour.
- **Next.js applications:** Web application structure, route and page composition, and client/server application boundaries.
- **Accessible interface systems:** Component APIs, semantic interaction patterns, Radix primitives, and responsive interface design.
- **Design systems:** Semantic design tokens, scoped CSS Modules, shared styling foundations, and consistent visual roles across applications.
- **Interaction architecture:** Framework-independent reducers, deterministic state transitions, event handling, and reusable interaction logic.
- **Developer experience:** Interfaces that make complex systems understandable through clear feedback, contextual actions, and predictable interaction.

## Development Tools, CLIs, and Reuse Platforms

- **CLI engineering:** Command design, configuration, project discovery, prompts, progress reporting, error handling, and automation workflows.
- **Registry and package systems:** Asset identity, manifests, dependency graphs, version resolution, artifact distribution, and library organization.
- **Installation tooling:** Package, source, and hybrid installation models; installation planning; conflict detection; safe filesystem writes; and modification-aware updates.
- **Git and GitHub integration:** Repository inspection, branch and commit workflows, webhook integration, and controlled automation around repository operations.
- **Reusable software design:** Building components, blocks, integrations, and framework-independent logic as installable capabilities rather than isolated snippets.

## Security, Reliability, and Quality

- **Security boundaries:** Least privilege, deny-by-default policy evaluation, explicit authorization, and separation of trusted control code from untrusted inputs or workloads.
- **Execution isolation:** Rootless containers, digest-pinned images, temporary execution environments, resource controls, and structured command arguments.
- **Identity and access:** Signed JWTs, ES256 verification, JWKS-based key distribution, session boundaries, and tenant-scoped authorization.
- **Filesystem and process safety:** Path confinement, controlled process execution, safe writes, and protection of existing user changes.
- **Reliability engineering:** Idempotency, state consistency, retry policies, timeout handling, cancellation, resumability, and recovery.
- **Testing and validation:** Unit, integration, contract, and end-to-end testing; schema fixtures; architecture checks; reducer invariants; and security-focused negative tests.

## Additional Domain-Specific System Design

Some portfolio work explores specialised domains beyond conventional web and backend applications. These areas should be read as domain-specific architecture and design knowledge where noted, not as a claim that every described platform capability has shipped.

- **Simulation and game-platform architecture:** Separating simulation authority, player identity, reusable capabilities, mission composition, and presentation.
- **Capability-based systems:** Defining reusable functionality through versioned contracts, dependencies, configuration schemas, permissions, and lifecycle rules.
- **3D content and creator workflows:** Godot editor tooling concepts, mission package formats, scene and asset workflows, and glTF/GLB interchange.

## Project Evidence

The capabilities above are reflected in these portfolio case studies:

- [Neuron](../projects/neuron.md) — runtime architecture, execution orchestration, Go, TypeScript SDKs, contracts, and durable workflows.
- [simplify.dev](../projects/simplify.md) — TypeScript monorepo, registry and dependency systems, CLI installation, React, Next.js, and design systems.
- [Gus](../projects/gus.md) — AI provider integration, structured generation, guarded automation, Git workflows, and policy-controlled execution.
- [Lazarus](../projects/lazarus-cloud.md) — interactive documentation, cross-language platform architecture, secure execution, identity, schemas, and state-driven interfaces.
- [ZERO](../projects/zero.md) — simulation-driven game-platform architecture, mission composition, capability contracts, and creator tooling design.

---

This document is the broad skills inventory. Role-specific resumes should select the capabilities most relevant to the position and support them with concrete examples from the corresponding project case studies.

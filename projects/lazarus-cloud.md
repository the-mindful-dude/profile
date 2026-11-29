# Lazarus

**Project ownership:** Owner  
**Repository:** [the-mindful-dude/lazarus-cloud](https://github.com/the-mindful-dude/lazarus-cloud)  
**Domain:** Interactive documentation, secure command execution, developer education, sandboxing

## Purpose

Lazarus connects technical documentation with the ability to execute the commands that documentation describes. Its purpose is to make learning and working with software more direct: a reader can understand a concept, compose a command in context, run it against a real environment, and inspect the actual output without leaving the documentation experience.

Traditional documentation separates explanation from practice. Readers copy commands into a separate terminal, lose the connection between instructions and results, and have to manage the execution environment themselves. Lazarus brings those activities into one coherent experience while treating command execution as a security-critical operation.

## What Lazarus is

Lazarus is a self-hostable interactive documentation and software execution platform. An **experience** combines explanatory content, a prepared execution environment, and structured metadata describing the commands and interactions relevant to the subject.

The reader can explore the documentation, inspect contextual command explanations and suggestions, compose commands—including commands not explicitly listed in the documentation—and execute them. Commands run in isolated, temporary, digest-pinned environments. The platform returns real process output as structured execution events that become part of an inspectable transcript.

Documentation remains the primary interface. The command composer and execution history are integrated into the reading flow rather than presented as a chatbot or a conventional terminal emulator.

## Core user experience

- **Read:** Open an experience containing an introduction, structured explanations, examples, and supporting references.
- **Explore:** Inspect commands and contextual suggestions, search the experience, and use task-oriented actions to understand possible operations.
- **Compose:** Edit a command in a persistent composer or enter a command that is not explicitly mentioned in the documentation.
- **Execute:** Submit the command for policy evaluation and execution in an isolated environment.
- **Inspect:** Receive actual standard output, standard error, exit status, and execution state as structured events.
- **Review:** Keep command and output blocks in a searchable transcript associated with the documentation that provided their context.

The interaction model distinguishes documentation prose, user-submitted commands, and runtime output. It also preserves reading position when new execution activity arrives, so the interface does not unexpectedly pull a reader away from the content they are examining.

## Security and execution model

Lazarus treats the path from authored content or user input to code execution as a primary trust boundary.

- **Isolated execution:** Commands run in temporary containers based on digest-pinned images, rather than directly on the host.
- **Rootless container runtime:** The execution boundary uses rootless Podman to reduce host privileges available to workloads.
- **Policy chokepoint:** Every command and runtime operation is evaluated by a central PolicyEvaluator. Policy is deny-by-default and applies equally to commands submitted by users and AI agents.
- **Structured commands:** Execution requests represent commands as structured arguments rather than accepting a shell script as an unrestricted execution contract.
- **Resource and lifecycle controls:** Execution environments have defined limits, cancellation and timeout behaviour, and a temporary lifecycle.
- **Tenant isolation:** The architecture defines tenant-scoped access and database isolation so one tenant's data and sessions are not exposed to another.
- **Identity verification:** Better Auth issues ES256-signed JWTs and publishes JWKS. Services validate tokens locally against the published keys instead of making an authentication network request for every operation.
- **Untrusted content handling:** Creator-authored experiences are validated against a versioned schema and treated as untrusted content when rendered or used to guide interactions.
- **Real output integrity:** The transcript represents what the process actually returned; output is not fabricated, inferred, or silently rewritten.

Lazarus is intentionally not a PTY-based terminal emulator. Its interaction model is built around discrete command executions and structured output events, making execution lifecycle, policy decisions, and transcript records explicit.

## Architecture

The platform separates the shared interaction model, contracts, identity, client applications, and execution control plane:

- **Web application:** A Next.js client responsible for page composition, documentation presentation, and binding the shared interaction model to the browser.
- **Desktop client:** A Tauri shell that can reuse the same interaction package rather than implementing a second interaction engine.
- **CLI:** A Go client for interacting with the platform and presenting execution results.
- **Control plane:** A .NET modular monolith that owns application services, execution coordination, policy evaluation, session lifecycle, and container operations.
- **Authentication service:** Better Auth provides identity, signed tokens, and the JWKS trust root.
- **Interaction package:** A framework-independent TypeScript reducer owns state transitions, transcript normalization, event application, suggestion ranking, search ordering, draft conflict handling, and stable block identity.
- **Experience specification:** A versioned JSON Schema defines the creator-authored documentation experience.
- **Interaction and session contracts:** Separate versioned JSON Schemas define client interaction data and session lifecycle descriptors.
- **Design tokens:** A single semantic token source generates typed TypeScript values and CSS custom properties for consistent presentation.
- **Infrastructure:** Container orchestration and local deployment configuration support a self-hosted installation on one machine.

The schemas are authoritative contracts. Generated TypeScript, C#, and Go types are derived from them, keeping the platform's clients and services aligned. The interaction package remains framework-free and contains no network, storage, clock, or UI dependencies; clients provide those capabilities at the boundary.

## Skills and engineering knowledge

- **System design:** Product boundaries across documentation, interaction, identity, command execution, and runtime infrastructure.
- **Security engineering:** Threat modeling, trust boundaries, deny-by-default authorization, least privilege, tenant isolation, and secure handling of untrusted content.
- **Sandboxing and container security:** Rootless containers, digest-pinned images, execution isolation, resource limits, and temporary runtime lifecycles.
- **API and contract design:** Versioned JSON Schemas, generated cross-language types, validation, compatibility, and explicit session and interaction protocols.
- **Distributed application architecture:** Separation of web, CLI, authentication, control-plane, and execution responsibilities.
- **State-machine design:** Reducers, deterministic state transitions, event processing, replay-safe transcript normalization, and stable identities.
- **Full-stack engineering:** TypeScript, Next.js, Go, .NET, and cross-language integration.
- **Authentication and identity:** ES256 JWTs, JWKS-based verification, session boundaries, and tenant-scoped authorization.
- **Developer experience and information design:** Interactive technical documentation, contextual command composition, structured output, and reading-oriented interface design.
- **Design systems:** Semantic tokens, generated CSS and TypeScript themes, and consistent interface roles.
- **Testing and assurance:** Schema fixtures, contract tests, reducer invariants, architecture checks, and security-focused negative tests.

## Project value

Lazarus makes technical knowledge actionable by joining explanation, command composition, execution, and real output in one environment. Its architecture places a strict policy and isolation boundary around execution while keeping the reading and interaction experience reusable across client applications.

# Neuron

**Project ownership:** Owner  
**Project:** [neuron-runtime/neuron](https://github.com/neuron-runtime/neuron)  
**Domain:** Composable software systems, execution runtimes, distributed systems

## Purpose

Neuron provides a runtime and composition model for building software systems from independent, executable capabilities. Its purpose is to make complex applications easier to assemble, operate, and extend without coupling the composition layer to the implementation language or execution technology of each capability.

As applications grow, orchestration logic can become tightly coupled to individual services, workers, libraries, and infrastructure. Neuron introduces explicit contracts between these parts. A system is described as an **Assembly**: a declaration of the capabilities it contains and the relationships through which they exchange data and control flow. The runtime executes that composition without needing to understand each capability's business logic.

## What Neuron is

Neuron is a capability-oriented application runtime built around three concepts:

- **Capability:** A logical unit of work with a defined identity, input parameters, and result contract. It describes what operation is available without embedding the machinery that executes it.
- **Assembly:** A declarative composition of capabilities. It defines bindings, data mappings, validation conditions, and execution relationships. It describes how a system is composed rather than implementing the capabilities themselves.
- **Capability Runtime:** The execution mechanism that hosts a capability. Neuron separates this boundary from the capability definition so implementations can use different languages and runtime technologies.

An Assembly can be authored in TypeScript or YAML. Both authoring surfaces are translated into a canonical manifest, allowing the compiler and runtime to operate on one language-independent representation.

## How it works

1. **Authoring:** Developers define capabilities, their contracts, and their relationships using the TypeScript SDK or YAML configuration.
2. **Canonicalization and validation:** The authoring loader produces a canonical Assembly manifest. Validation checks its structure and relationships before compilation.
3. **Compilation:** The compiler transforms the canonical manifest into the runtime representation and execution plan. It remains independent of the source authoring language.
4. **Runtime resolution:** External capability runtimes are resolved against declared version requirements, verified, installed, and frozen to exact versions for the registered Assembly. Built-in capabilities execute in-process.
5. **Execution:** N.O.R.E. (Neuron Operational Runtime Engine) instantiates Assemblies, schedules eligible capabilities, dispatches work to the appropriate runtime, and coordinates results and state transitions.
6. **Inspection and control:** The CLI provides project initialization, building, registration, runtime management, execution, and instance operations.

The separation between authoring, compilation, module resolution, and execution keeps the runtime independent of TypeScript syntax, YAML parsing, and the implementation details of external capabilities.

## Core capabilities

- **Declarative composition:** Explicit capability identities, bindings, mappings, and conditional validation describe how work moves through an Assembly.
- **Multiple authoring surfaces:** TypeScript provides typed, programmatic Assembly definitions; YAML provides a configuration-oriented alternative. Both converge on the same manifest.
- **Language-independent execution:** Capabilities communicate through contracts rather than requiring the runtime to understand their implementation language.
- **Multiple execution boundaries:** Built-in in-process capabilities and external process or WebAssembly runtimes share the same capability model.
- **Module lifecycle management:** Registries, semantic-version resolution, immutable package artifacts, verification, installation, and version freezing provide a controlled runtime dependency model.
- **Execution policies:** Per-capability configuration can define execution mode, timeout, retry policy, and backoff behaviour.
- **Durable waits and resumption:** Capabilities can suspend while waiting for a signal or timer and later resume through a delivery payload. Durable scheduling handles timer expiry, deadline policies, dispatch intents, and recovery across runtime restarts.
- **Concurrency and execution isolation:** The runtime coordinates independent capability execution, tracks attempts and logical operations, and uses explicit transitions to preserve execution consistency.
- **Built-in capabilities:** Foundational operations cover value composition, HTTP requests, command execution, and confined filesystem access.
- **Developer tooling:** The CLI supports project scaffolding, build and registration, module and provider management, and execution and instance control.

## Architecture

Neuron is organized around distinct runtime and SDK boundaries:

- **Application layer:** The Go CLI, project configuration, authoring loaders, compiler, module and provider resolution, installation, and runtime client.
- **N.O.R.E. runtime:** Assembly registration, instance lifecycle, scheduling, execution state, event delivery, waiting, retries, recovery, and capability dispatch.
- **Canonical shared contracts:** Types and protocols defining the boundary between the application layer and runtime.
- **TypeScript Assembly SDK:** Typed APIs for describing capabilities, contracts, expressions, and Assembly composition.
- **Executor SDKs:** Go and .NET interfaces for implementing external capability runtimes.
- **Providers and stores:** Components responsible for obtaining, verifying, installing, and locating external runtime artifacts.

The architecture is contract-driven. The compiler transforms canonical data; it does not parse source languages, download modules, or execute capabilities. The runtime consumes compiled structures; it does not need to know how an Assembly was authored.

## Skills and engineering knowledge

- **System design and software architecture:** Boundaries between composition, compilation, dependency resolution, runtime orchestration, and execution.
- **Distributed systems:** Independent execution, runtime boundaries, event-driven coordination, retries, and recovery.
- **Execution-engine design:** Dependency graphs, conditional transitions, scheduling, suspension, resumption, and deadlines.
- **Go engineering:** Runtime and application modules, interfaces, concurrency, state transitions, and testable services.
- **TypeScript SDK design:** Typed authoring APIs, schema validation, manifest generation, and developer tooling.
- **API and protocol design:** Stable capability contracts and language-neutral communication boundaries.
- **Dependency and artifact management:** Semantic versioning, resolution, immutable artifacts, integrity verification, installation, and version pinning.
- **Reliability engineering:** Idempotency, durable state, timer ownership, optimistic concurrency, restart recovery, and failure handling.
- **Security engineering:** Treating external runtimes as untrusted execution units and constraining process, network, and filesystem operations.
- **Testing strategy:** Unit, contract, integration, and end-to-end validation across compiler, scheduler, storage, SDK, and runtime boundaries.

## Project value

Neuron provides a reusable foundation for systems whose behaviour is composed from independent executable units. Its central contribution is the separation of **what a system does** from **how each part is implemented and executed**, enabling applications to evolve their capabilities and execution infrastructure without rewriting the composition model.

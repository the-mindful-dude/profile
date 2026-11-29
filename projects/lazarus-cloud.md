# Lazarus

**Repository:** [the-mindful-dude/lazarus-cloud](https://github.com/the-mindful-dude/lazarus-cloud)  
**My role:** Creator and architect/developer  
**Project type:** Interactive documentation and controlled software execution

## Overview

Lazarus is designed to connect technical documentation with real command execution. A user reads an experience, composes a command in that context, and runs it in an isolated environment. The result is actual program output, recorded alongside the command and the documentation context—not simulated terminal output.

The product is deliberately not a chatbot or a browser-based terminal emulator. Documentation is the primary experience; command execution is a contextual capability.

## Architecture and Security Model

The intended platform is self-hostable on a single machine. Its architecture separates a Next.js web client, a Go CLI, a .NET control plane, and a standalone authentication service. The control plane is designed as a modular monolith, with container execution and related operations behind a mandatory policy-evaluation boundary. Rootless Podman provides the planned isolated execution environment.

Security is a primary architecture constraint because creator-authored content and user- or agent-submitted commands are untrusted inputs. The design specifies deny-by-default command policy, bounded execution resources, digest-pinned images, path-containment checks, tenant isolation, and locally verifiable ES256/JWKS authentication. Documentation is treated as data: it is parsed and validated at publication time, with allow-listed components rather than arbitrary executable MDX. Commands are represented as argument lists rather than shell-interpolated command strings. The product intentionally excludes PTY-based interactive terminal sessions.

## Implemented Foundations

The strongest implemented layer in the current repository is the shared TypeScript foundation:

- **Versioned contracts and schemas** define the experience, interaction, and session data structures. Generated TypeScript types provide a common contract for packages and clients.
- **Framework-free interaction core** contains a pure reducer for context changes, command drafts, draft conflicts, suggestions, actions, notices, and execution events. It has no React or DOM dependency, so different clients can share the same interaction rules.
- **Transcript normalisation** converts structured execution events into stable transcript blocks. Event-derived identifiers allow replayed events to be deduplicated, preserving a consistent history during reconnection.
- **Semantic design tokens** provide the source for shared visual values and generated exports, rather than distributing arbitrary styling decisions across clients.

The repository includes tests around the contracts, reducer transitions, event/transcript handling, ranking, token roles, and schema compatibility.

## Engineering Decisions

The shared interaction model is implemented once so that web, CLI, and a future desktop client do not create separate versions of the same state machine. The transcript is a record of execution events, not a raw scrollback buffer; identity and sequence information make event handling deterministic. Security boundaries are expressed as architecture and policy requirements before the execution service is implemented.

## Current Scope and Status

Lazarus is still an early-stage project and is not an end-to-end execution platform yet. The current repository contains substantial architecture and threat-model documentation, implemented TypeScript contracts and interaction/token packages, and early web and CLI scaffolding. The .NET control plane and authentication service are specified in the architecture but do not yet have their application implementation in this repository. Real remote command execution, the complete web experience, and production authentication therefore should not be described as delivered functionality.

The project demonstrates system architecture, security-focused design, contract engineering, and implementation of reusable, framework-independent client foundations.

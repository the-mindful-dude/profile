# Muhammad Awaisu Ahmed

**Senior Software Engineer**

Kano, Nigeria  |  muhammad.awaisu.ahmed@gmail.com  |  +234 813 805 3350

X: @TheMindfulDude1  |  LinkedIn: linkedin.com/in/muhammad-a-ahmed  |  GitHub: github.com/the-mindful-dude

## Professional Summary

Senior Software Engineer with professional experience in backend engineering and a broad independent engineering practice across application development, APIs, development platforms, and runtime systems. Experienced in translating product and operational needs into system designs, useful software, and maintainable application behaviour. Work spans TypeScript and JavaScript, React and Next.js, Node.js, Go, C#/.NET, data systems, and AI-enabled workflows. Takes a practical approach to requirements, system boundaries, integration, security, testing, and cross-functional delivery.

## Engineering Capabilities

- **Software design:** Requirements analysis, application architecture, modular design, system boundaries, API design, data modelling, and versioned contracts.
- **Application engineering:** TypeScript, JavaScript, Node.js, React, Next.js, Go, C#/.NET, web applications, backend services, and command-line applications.
- **Platforms and runtime systems:** Registries, dependency resolution, execution models, workflow orchestration, durable state, and cross-language integration.
- **AI integration and engineering:** LLM provider integration, prompt and context design, structured generation, guarded automation, and controlled AI-assisted development.
- **Quality and reliability:** Testing, debugging, validation, security boundaries, access control, process safety, and maintainable software design.

## Professional Experience

**All For Tech Empowerment Foundation  |  Senior Software Engineer (Backend Engineering) & Internship Coordinator**

_2024–Present  |  Kano, Nigeria  |  Hybrid  |  allfortech.org_

- Build and extend software supporting the organisation’s programmes and operational needs, with responsibility spanning backend engineering, application features, and organisational systems.
- Design and maintain backend APIs and the data flows that support application features; manage and maintain the organisation’s primary database.
- Investigate complex technical issues, resolve backend problems, and help colleagues work through difficult engineering challenges in a small cross-functional team.
- Coordinate internship activities and contribute to planning and organising online and in-person events alongside engineering responsibilities.

### Selected organisational software work

**Think-Ink — AI Content Generation Platform**

_Repository: [AllForTech/Think-Ink_content_generator](https://github.com/AllForTech/Think-Ink_content_generator)_

- Built and extended AI-assisted content-generation workflows using Google Gemini through the Vercel AI SDK, including streamed generation and prompt/context refinement.
- Connected web research and URL extraction to generation workflows, and implemented content persistence and retrieval using Supabase, PostgreSQL, and Drizzle ORM.
- Worked on authentication, protected application routes, dashboard content management, API-key handling, webhooks, and image-storage workflows.


<!-- PAGEBREAK -->

# Professional Experience and Learning

**Additional contributions and independent engineering**

## Community and Open-Source Contribution

**3Kobo — Open-Source EdTech and Language Infrastructure**

_Repository: [AllForTech/3kobo](https://github.com/AllForTech/3kobo)  |  Contribution: [Project-ideas proposal](https://github.com/AllForTech/3kobo/pull/1)_

Authored a Google Summer of Code project-ideas proposal for a technical-vocabulary initiative focused on Hausa, Yoruba, and Igbo. The proposal framed potential work across multilingual data structures and validation, contributor-facing tools, public APIs, and offline-first learning experiences.

## Independent Engineering Work

Alongside my organisational role, I own and develop independent software projects. They demonstrate work across application engineering, platform architecture, development tools, AI integration, security, and runtime design. The following five case studies are each presented on a separate page.

- **Neuron** — Runtime for composing and operating systems from independent executable capabilities.
- **Gus** — AI-assisted CLI for organising repository changes through reviewable Git workflows.
- **simplify.dev** — Registry-led platform for discovering, installing, and adapting reusable software assets.
- **Lazarus** — Interactive documentation and controlled command-execution platform architecture.
- **ZERO** — Modular, simulation-driven 3D game-platform architecture and creator workflows.

## Education and Professional Learning

**Self-Directed Software Engineering Study**

_2021–Present_

Self-taught software engineer with sustained independent, project-based learning across software engineering fundamentals, application and system design, backend development, APIs, data systems, frontend application development, runtime systems, AI integration, testing, reliability, and security. Practical learning is supported by building software, investigating technical problems, and applying new concepts in engineering work.

## Technical Breadth

**Languages and platforms:** TypeScript, JavaScript, Go, C#, .NET, Node.js, React, Next.js, Godot, and GDScript.

**Engineering areas:** Application and system architecture; APIs and data modelling; backend and web application development; CLI and development tools; runtime and workflow systems; AI integration; identity and security; testing and reliability; design systems.


<!-- PAGEBREAK -->

# Neuron

**Composable software runtime and capability platform**

_Role: Project Owner  |  Repository: [neuron-runtime/neuron](https://github.com/neuron-runtime/neuron)_

## Why this project exists

Application composition can become tightly coupled to the language, service, or execution technology behind each component. Neuron addresses that problem by giving independent capabilities clear contracts and a shared way to describe how they work together.

## Overview

Neuron is a runtime for building and operating software systems from executable capabilities. A system is described as an Assembly: the capabilities it uses and the relationships between them. The runtime compiles that description and coordinates execution without needing to understand each capability’s business logic. TypeScript and YAML authoring converge on one canonical representation, while capabilities can run in supported execution environments.

## Engineering contribution

- Designed and implemented the capability and Assembly model, keeping system composition separate from the implementation of individual capabilities.
- Built the Go-based application and runtime tooling for authoring, validation, compilation, dependency resolution, registration, and execution.
- Developed TypeScript authoring APIs and language-neutral contracts that let independently implemented capabilities work within one system.
- Worked on execution scheduling, lifecycle management, retries, durable waits, resumption, and recovery across runtime operations.
- Established verification and testing across the compiler, runtime, SDKs, providers, and execution boundaries.

## Skills and engineering knowledge

Runtime and execution-engine design; Go application engineering; TypeScript SDK design; system composition; distributed systems; API and contract design; dependency and artifact management; scheduling and workflow orchestration; reliability; testing.

## Technology

Go, TypeScript, YAML, WebAssembly, .NET SDK integration, JSON Schema, Protobuf.


<!-- PAGEBREAK -->

# Gus

**AI-assisted Git workflow automation**

_Role: Project Owner  |  Repository: [the-mindful-dude/gus](https://github.com/the-mindful-dude/gus)_

## Why this project exists

Organising repository changes into clear, reviewable work takes judgment: related changes need to be grouped, work needs a clear explanation, and consequential repository operations need to remain under the user’s control. Gus applies AI to the planning task without handing repository access to the model.

## Overview

Gus is a command-line tool that inspects repository changes and proposes a structured Git workflow. It can recommend how work should be grouped and presented, while the application validates the proposed plan and carries out only the operations allowed by configured approval rules. The design keeps AI-assisted judgment separate from repository changes.

## Engineering contribution

- Designed and built the CLI workflow for inspecting repository changes, preparing plans, reviewing proposed actions, and checking the resulting repository state.
- Integrated Google and OpenAI model providers to interpret repository context and return structured workflow recommendations.
- Applied explicit validation and configurable approval rules before repository changes are carried out.
- Protected existing local work through repository-state checks and safeguards against unintended changes.
- Designed resumable workflows and post-operation verification so interrupted work can be continued and reviewed.

## Skills and engineering knowledge

AI integration; prompt and context design; structured generation; TypeScript and Node.js CLI engineering; Git workflow automation; workflow orchestration; policy and approval design; state consistency; process safety; testing and validation.

## Technology

TypeScript, Node.js, Vercel AI SDK, Google and OpenAI providers, Zod, Git.


<!-- PAGEBREAK -->

# simplify.dev

**Registry-driven platform for reusable software**

_Role: Project Owner  |  Repository: [the-mindful-dude/simplify](https://github.com/the-mindful-dude/simplify)_

## Why this project exists

Teams repeatedly rebuild more than interface components: they recreate state, accessibility, integrations, loading and error handling, and the surrounding workflows. simplify.dev treats complete software capabilities as reusable assets that can be discovered, configured, installed, and adapted in an existing application.

## Overview

simplify.dev is a development platform organised around a registry, command-line installer, and web catalogue. Its asset model covers UI components, functional blocks, framework-independent logic, integrations, recipes, templates, and libraries. The platform is designed to support package-based, source-based, and hybrid installation while preserving clear ownership of the code inside a consuming project.

## Engineering contribution

- Designed the asset taxonomy, metadata model, library relationships, and versioning approach for reusable software beyond isolated snippets.
- Defined registry and installation workflows covering dependency resolution, compatibility, package and source delivery, and hybrid installation.
- Designed safeguards for existing project files, including conflict handling and modification-aware updates.
- Established the boundaries between registry services, CLI workflows, the web catalogue, GitHub integration, and shared UI foundations.
- Designed a TypeScript-first monorepo and shared design system to keep the platform’s catalogue and reusable assets consistent.

## Skills and engineering knowledge

Development-platform architecture; registry and package-system design; TypeScript and monorepo engineering; dependency resolution; CLI design; React and Next.js application architecture; API and schema design; filesystem safety; design systems; software developer experience.

## Technology

TypeScript, Node.js, React, Next.js, pnpm, Turborepo, Radix UI, CSS Modules.


<!-- PAGEBREAK -->

# Lazarus

**Interactive documentation and controlled command execution**

_Role: Project Owner  |  Repository: [the-mindful-dude/lazarus-cloud](https://github.com/the-mindful-dude/lazarus-cloud)_

## Why this project exists

Technical documentation often explains a command but separates the reader from the environment needed to try it. Lazarus brings explanation, command composition, execution, and output into one learning experience, while treating execution as a security-sensitive operation.

## Overview

Lazarus is an interactive documentation and software-execution platform designed around real command execution in temporary isolated environments. Readers can explore an experience, compose commands, run them, and inspect the actual output alongside the material that explains the task. The product architecture separates documentation, interaction, identity, execution control, and runtime infrastructure.

## Engineering contribution

- Defined the product experience connecting technical explanations, command discovery, command composition, execution, and searchable output.
- Designed the platform boundaries across web, desktop, CLI, authentication, and a central execution control plane.
- Specified a security model based on isolated temporary environments, explicit policy decisions, resource limits, and controlled command execution.
- Designed shared interaction and session contracts so clients can present the same execution and transcript behaviour.
- Addressed identity, tenant separation, and reusable design-system foundations as part of the overall platform architecture.

## Skills and engineering knowledge

Platform and system architecture; security engineering; execution isolation; authentication and access design; API and contract design; cross-language integration; state-driven interfaces; technical learning; design systems; reliability.

## Technology

TypeScript, Next.js, Go, C#/.NET, Tauri, rootless Podman, Better Auth, JSON Schema.


<!-- PAGEBREAK -->

# ZERO

**Modular, simulation-driven 3D game platform**

_Role: Project Owner  |  Repository: [the-mindful-dude/zero](https://github.com/the-mindful-dude/zero)_

## Why this project exists

A new game mission should not need to rebuild character movement, physics, interaction, artificial intelligence, and other foundational systems. ZERO separates the reusable simulation foundation from the mission-specific experience so different scenarios can use consistent game rules.

## Overview

ZERO is a game-platform architecture built around a reusable runtime, creator tooling, and a mission ecosystem. It separates the player’s persistent character identity, authoritative simulation systems, reusable gameplay capabilities, mission composition, and presentation. A mission defines its world and objectives by combining platform capabilities rather than owning a separate set of core simulation rules.

## Engineering contribution

- Designed the platform model connecting the player-facing game, Godot-based creator environment, and mission-distribution ecosystem.
- Defined clear ownership boundaries between player identity, physics and physiology, gameplay capabilities, mission rules, and presentation.
- Designed mission and capability contracts covering configuration, dependencies, lifecycle, permissions, compatibility, and validation.
- Planned creator workflows for composing missions, configuring capabilities, testing experiences, and preparing distributable content.
- Considered Android constraints, offline play, mission isolation, and scalable simulation detail as core platform requirements.

## Skills and engineering knowledge

Game-platform architecture; simulation and gameplay systems design; system boundaries; contract and schema design; Godot and GDScript; 3D asset pipelines; mobile constraints; creator-tooling design; resource management; product architecture.

## Technology

Godot 4.7.2, GDScript, Android, glTF 2.0 / GLB.
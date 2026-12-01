# Muhammad Awaisu Ahmed

**Senior Software Engineer**

Kano, Nigeria  |  [muhammad.awaisu.ahmed@gmail.com](mailto:muhammad.awaisu.ahmed@gmail.com)  |  [+234 813 805 3350](tel:+2348138053350)

[X: @TheMindfulDude1](https://x.com/TheMindfulDude1)  |  [LinkedIn: muhammad-a-ahmed](https://www.linkedin.com/in/muhammad-a-ahmed)  |  [GitHub: the-mindful-dude](https://github.com/the-mindful-dude)

## Professional Summary

Senior Software Engineer who takes software from problem to working design: application development, system design, backend services and APIs, frontend applications, developer platforms and software infrastructure. Combines professional engineering and team support at All For Tech Empowerment Foundation with independent work on runtimes, developer tools and platform architecture. Values clear structure, safe behaviour and software that others can maintain.

## Engineering Capabilities

- **Software Engineering and Architecture:** Requirements analysis, system design, modular architecture, technical decision-making.
- **Application and Web Engineering:** TypeScript, JavaScript, React, Next.js, command-line applications, design systems.
- **Backend, APIs and Data Systems:** Node.js, Go, C#/.NET, API design, data modelling, database management.
- **Platforms, Runtime Systems and Automation:** Runtime design, workflow orchestration, developer tooling, dependency management.
- **AI Integration:** Language-model integration, structured outputs, approval-controlled automation, AI-assisted engineering with human review.
- **Quality, Security and Reliability:** Testing, debugging, access control, isolated execution, failure recovery.

## Professional Experience

### Senior Software Engineer (Backend Engineering) and Internship Coordinator

**All For Tech Empowerment Foundation**  |  [allfortech.org](https://allfortech.org)

_2024–Present  |  Kano, Nigeria  |  Hybrid_

All For Tech applies technology to challenges affecting underserved communities.

- Carry senior backend engineering responsibility for software the organisation develops and maintains.
- Manage and maintain the organisation's primary database.
- Design and maintain backend APIs, data flows and integrations behind application features.
- Build and extend software, including web platforms, that supports programmes and operations.
- Diagnose complex technical problems and help colleagues resolve difficult engineering challenges.
- Coordinate the internship programme's activities and help organise online and in-person events.

## Community Contribution

### 3Kobo: open-source technical education initiative

[Repository](https://github.com/AllForTech/3kobo)  |  [Project-ideas proposal](https://github.com/AllForTech/3kobo/pull/1)

Wrote a Google Summer of Code project-ideas proposal for developing technical vocabulary in Hausa, Yoruba and Igbo. It outlines possible work on translation data, contributor interfaces, a public API and an offline-first mobile application. The contribution is the proposal; it does not include building those systems.

<!-- PAGEBREAK -->

# Neuron

**A runtime for building applications from independent components**

_Project owner  |  Repository: [neuron-runtime/neuron](https://github.com/neuron-runtime/neuron)_

## Problem and purpose

As applications grow, the logic that connects their parts often becomes tied to the language and technology of each part. Changing or reusing one component then means reworking others. Neuron was created to separate how an application is put together from how each component is built.

## Project overview

Neuron is a software runtime that lets independently developed capabilities be combined into larger applications. Developers describe what a system should do and how its parts connect; the runtime coordinates the work, including across different implementation technologies.

## Engineering contribution

- Designed a reusable runtime and composition model that keeps application structure independent of individual components.
- Built the core runtime and command-line tooling in Go.
- Developed TypeScript libraries for defining applications, with integration for components written in other languages.
- Engineered the coordination of running work, including scheduling, retries, pausing, resuming and recovery after interruption.
- Established automated testing across the runtime and its developer libraries.

## Skills and engineering knowledge

Runtime and system architecture; distributed systems; execution orchestration; cross-language engineering; developer library and API design; reliability engineering; testing.

## Technologies

Go, TypeScript, WebAssembly, .NET.

<!-- PAGEBREAK -->

# Gus

**AI-assisted organisation of Git changes into branches and commits**

_Project owner  |  Repository: [the-mindful-dude/gus](https://github.com/the-mindful-dude/gus)_

## Problem and purpose

After a period of work, developers often face a mixed set of changes that must be grouped, described and committed. Doing this well takes judgment and time, and automating it carelessly risks damaging work. Gus was created to assist with that judgment while keeping the developer in control.

## Project overview

Gus is a command-line tool that uses AI to analyse changes in a Git repository and recommend how to organise them into branches and commits. It validates each recommendation and keeps repository operations under explicit application rules and user approval. It is not an AI coding agent: it organises changes and does not write code.

## Engineering contribution

- Designed and built the full command-line workflow, from analysing changes to reviewing and applying a plan.
- Integrated Google and OpenAI models to produce structured, checkable recommendations.
- Built validation and configurable approval rules that govern every repository change.
- Protected existing work with checks before and after operations, and support for resuming interrupted tasks.

## Skills and engineering knowledge

AI integration in real software workflows; AI feature design; Git workflow automation; safe automation and user approval; command-line application development; application architecture; reliability; testing.

## Technologies

TypeScript, Node.js, Vercel AI SDK, Google and OpenAI models, Git.

<!-- PAGEBREAK -->

# simplify.dev

**A platform for installing and adapting reusable software capabilities**

_Project owner  |  Repository: [the-mindful-dude/simplify](https://github.com/the-mindful-dude/simplify)_

## Problem and purpose

Developers repeatedly rebuild the same functionality: forms, dashboards, data tables, service integrations and the loading, error and accessibility behaviour around them. Copied snippets cover only part of the job. simplify.dev was created to make complete capabilities reusable.

## Project overview

simplify.dev is a developer platform where reusable software can be discovered through a web application and installed through a command-line tool. It covers interface components, larger feature blocks, application logic, integrations and templates, which developers can use as managed packages or as source code they adapt.

## Engineering contribution

- Designed the product and platform architecture connecting the web catalogue, command-line tool and software registry.
- Defined how reusable assets are organised, versioned and combined with their dependencies.
- Designed installation that respects existing project files and local modifications.
- Designed the web experience and a shared design system for consistent, accessible interfaces.
- Structured the codebase as a TypeScript monorepo with clear boundaries between platform parts.

## Skills and engineering knowledge

Product thinking; developer-platform architecture; command-line engineering; package systems and dependency management; web application engineering; design systems; safe file handling; developer experience.

## Technologies

TypeScript, React, Next.js, Node.js, pnpm, Turborepo.

<!-- PAGEBREAK -->

# Lazarus

**Interactive documentation with safe command execution**

_Project owner  |  Repository: [the-mindful-dude/lazarus-cloud](https://github.com/the-mindful-dude/lazarus-cloud)_

## Problem and purpose

Technical documentation explains commands but leaves readers to try them somewhere else, where instructions and results become disconnected. Lazarus was designed to close the gap between reading about a tool and practising with it.

## Project overview

Lazarus is a platform design that connects documentation with practical command execution. People can learn a concept, try the commands and inspect the results in one environment. Because running commands carries risk, execution happens in isolated, temporary environments.

## Engineering contribution

- Designed the integrated experience of reading, composing commands, running them and reviewing output.
- Designed an architecture spanning web, desktop and command-line applications with shared behaviour.
- Defined a security approach based on isolated execution, restricted permissions and resource limits.
- Designed identity and access boundaries that keep users and organisations separate.
- Specified shared data contracts so components written in different languages work consistently.

## Skills and engineering knowledge

Platform and system architecture; security-conscious design; isolated execution; authentication and access control; cross-language platform design; API contracts; developer education and interface design.

## Technologies

TypeScript, Next.js, Go, C#/.NET, Tauri, containers.

<!-- PAGEBREAK -->

# ZERO

**Architecture for a reusable, simulation-driven 3D game platform**

_Project owner  |  Repository: [the-mindful-dude/zero](https://github.com/the-mindful-dude/zero)_

## Problem and purpose

New game missions often rebuild the same foundations, such as movement, physics, interaction and character behaviour. ZERO was designed so that one set of simulation systems can support many different mission experiences with consistent rules.

## Project overview

ZERO is an architecture and platform design for a 3D game, not a completed or released game. Shared simulation systems and gameplay capabilities sit beneath individual missions. A player application runs the experiences, and creator tooling built on the Godot editor is intended for composing them.

## Engineering contribution

- Designed the separation between shared game systems and individual mission experiences.
- Designed how gameplay capabilities are defined, combined and reused across missions.
- Defined the relationship between the player application, creator tooling and mission distribution.
- Planned for mobile device constraints, offline play and adjustable simulation detail.

## Skills and engineering knowledge

Game-platform architecture; simulation design; modular system design; interface contract design; creator-tooling design; mobile and offline considerations; product architecture.

## Technologies

Godot, GDScript, Android, glTF.

<!-- PAGEBREAK -->

## Professional Learning

**Self-directed software engineering study, 2021–Present**

Project-based learning in software fundamentals, application and system design, backend and frontend development, APIs and data, runtime systems, AI integration, testing and security.

## Technical Breadth

**Languages:** TypeScript, JavaScript, Go, C#, GDScript.

**Frameworks and platforms:** Node.js, .NET, React, Next.js, Godot.

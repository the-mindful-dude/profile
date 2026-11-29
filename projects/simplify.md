# simplify.dev

**Repository:** [the-mindful-dude/simplify](https://github.com/the-mindful-dude/simplify)  
**My role:** Creator and developer  
**Project type:** Registry-driven developer platform

## Overview

simplify.dev is designed to make substantial software building blocks reusable and installable in existing applications. It goes beyond distributing isolated UI components: the registry model includes components, functional blocks, framework-independent logic, integrations, recipes, templates, and libraries.

The goal is to let developers discover an asset, understand its dependencies, choose how it should be installed, and retain control over the implementation and their application architecture.

## System Design

The platform is organised around a typed asset manifest and a registry-driven dependency model. Assets have stable identities, categories, versions, implementation targets, licensing and publisher metadata, dependencies, and installation definitions. Libraries group related assets while preserving their individual identities.

The registry layer validates manifests and resolves dependency graphs, installation modes, version constraints, package dependencies, file mappings, and configuration changes. It detects conditions such as dependency cycles, missing assets, incompatible versions, and duplicate file targets.

The CLI connects this model to a consuming project. Its installation planning path detects the project context, resolves the requested asset and dependencies, selects a supported installation mode, checks target paths and existing files, and prepares an installation plan. Package, source, and hybrid installation modes allow the implementation to remain in a package or be copied into the consuming project where it can be owned and edited.

File operations are treated as an engineering boundary. The installer checks path containment and existing-file conflicts; its safe-write utility uses temporary files and atomic replacement, with optional backups and rollback support. The registry artifact resolver also validates asset identifiers, versions, and source paths before constructing filesystem paths.

## Application and UI Foundation

The web application provides a registry browser for searching, filtering, sorting, and inspecting assets and libraries from the registry source. Server-side registry access is separated from client-side presentation through explicit repository and view-model boundaries.

The shared UI package exposes a deliberate public API for primitives, layouts, navigation, and overlays. It uses semantic design tokens, CSS Modules, responsive component contracts, and accessible interaction primitives rather than scattering visual decisions through the application.

The monorepo also contains reusable core and registry modules, schema definitions, GitHub integration code, and a registry API for signed webhook ingestion. The workspace uses TypeScript, React, Next.js, pnpm, Turborepo, and Vitest across its packages and applications.

## Engineering Decisions

A key design choice is to keep asset identity and dependency resolution independent of the installation mechanism. Another is to make source installation explicit and safe, rather than silently overwriting files in a developer's project. The web application's registry adapter is kept server-side, while the browser consumes a defined snapshot model. The UI package and token system provide a consistent component contract without requiring consumers to depend on internal file paths.

The recent UI-foundation and modularisation work also established clearer boundaries between core functionality, registry access, the web application, and shared UI.

## Status

simplify.dev is under active development and is not presented as production-ready. The repository contains working registry, CLI, UI, and web foundations, with the platform's architecture and public contracts continuing to evolve.

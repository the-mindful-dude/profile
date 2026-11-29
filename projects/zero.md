# ZERO

**Project ownership:** Owner  
**Repository:** [the-mindful-dude/zero](https://github.com/the-mindful-dude/zero)  
**Domain:** Game systems architecture, simulation, mission platforms, creator tooling

## Purpose

ZERO is designed to make a broad range of 3D action and simulation experiences possible on one reusable game foundation. Its purpose is to separate the underlying simulation systems from the missions that use them, so creators can define different experiences without rebuilding character movement, physics, interaction, physiology, artificial intelligence, or other foundational gameplay systems for every mission.

Rather than treating missions as fixed content inside a single genre-specific game, ZERO treats a mission as a composition of reusable capabilities. The runtime owns the world and simulation rules; a mission defines the situation, environment, objectives, constraints, and the combination of capabilities that shape the player's experience.

This architecture supports experiences such as stealth escapes, covert assignments, pursuits, rescue operations, investigations, and survival scenarios on the same underlying platform.

## What ZERO is

ZERO is a modular, simulation-driven 3D game platform built on Godot. It has three connected parts:

- **ZERO Game:** The player-facing Android application and runtime. It renders the world, simulates characters and environments, executes missions, manages installed content and local saves, and presents controls based on the player's available actions.
- **ZERO Creator Plugin:** A Godot EditorPlugin written in GDScript. It provides the authoring environment for configuring missions, capabilities, objectives, events, cameras, AI, physics, interfaces, controls, and mission validation and export. It uses Godot's existing editor, scene, animation, asset-import, and physics tools rather than introducing a second engine.
- **ZERO Mission Ecosystem:** An optional distribution layer for discovering, installing, updating, and managing official and community-created missions. It supports mission metadata, compatibility, attribution, and moderation; installed offline-capable missions do not depend on the ecosystem being reachable during play.

The central rule is: **a mission defines an experience, not its own game engine.**

## Platform model

ZERO separates three concerns that conventional game architectures often mix together:

1. **Player character:** A persistent, player-owned identity with appearance, equipment, progression, and applicable attributes. The character exists independently of a mission and can be used across different experiences.
2. **Capabilities:** Reusable gameplay and simulation systems exposed through stable contracts. Examples include movement, climbing, driving, stealth, interaction, injury, medical treatment, hacking, investigation, and AI behaviours.
3. **Mission:** A declarative composition that defines the world, situation, objectives, events, restrictions, execution mode, and capabilities available for that experience.

A mission can configure and combine capabilities, but it does not own their authoritative simulation state. This prevents a mission's presentation or custom logic from inventing physical or physiological outcomes.

## Simulation architecture

The platform is organized around clear ownership of state and responsibility:

- **Player and avatar systems:** Maintain persistent character identity, body configuration, equipment conventions, and avatar binding across missions.
- **Simulation systems:** Own authoritative physical and world state. Physics determines physical outcomes; physiology determines injury, bleeding, pain, consciousness, and treatment consequences; AI and perception govern character awareness and behaviour.
- **Capability layer:** Exposes reusable actions and systems through versioned contracts. A capability declares its identity, version, dependencies, configuration schema, actions, events, lifecycle, save and network interfaces, resource budget, and permissions.
- **Mission runtime:** Loads a mission, establishes its isolated context, activates its declared capabilities, coordinates objectives and events, and applies mission-specific rules.
- **Presentation and platform layer:** Renders the world, manages cameras and interface presentation, exposes controls, handles local saves, and manages installed mission content.

The separation of simulation from presentation is important: a visual effect or interface indicator reflects authoritative state; it does not determine that state. For example, an injury system owns the character's condition, while a mission interprets that condition for objectives and a presentation system communicates it to the player.

## Mission and capability contracts

Missions are distributed as ZIP-compatible .zero-mission packages containing a structured JSON definition and validation schema. The package format is designed to carry mission metadata, compatibility requirements, environment and asset references, capability declarations, objectives, events, and configuration.

Capabilities are reusable platform features rather than scripts copied into individual missions. Their contracts define what a mission can request and how the runtime interacts with them. Advanced capabilities are intended to integrate through reviewed SDK interfaces; ordinary mission packages do not receive unrestricted access to native code, the host device, or the network.

Each mission runs in its own context, with its own entities, events, resources, and progress. Mission isolation protects global runtime state and prevents one mission from altering another mission's saved progress. Player identity remains outside the mission namespace; temporary mission-specific equipment or condition policies are handled through explicit binding and lifecycle rules.

## Player experience and simulation principles

- **Persistent player identity:** The player's selected character is carried across missions rather than replaced by mission-specific avatars.
- **Simulation-owned consequences:** Physical, anatomical, and environmental outcomes are determined by their owning simulation systems.
- **Anatomical physiology:** Injury is represented through body regions and distinct effects such as bleeding, pain, impaired movement, and treatment.
- **Flexible presentation:** First-person, third-person, side-on/2.5D, vehicle chase, cockpit, and top-down camera profiles alter presentation without creating separate gameplay systems.
- **Dynamic interaction:** Controls and available actions reflect the capabilities and conditions that apply to the current character and mission.
- **Scalable simulation fidelity:** Simulation detail can be adjusted according to relevance and available device resources.
- **Offline-first play:** Built-in missions and installed missions that declare local execution can run without an account or network connection. Online modes are explicitly declared and use an authoritative network model.

## Technology and engineering foundation

The platform uses Godot 4.7.2 stable as its game engine, with GDScript for runtime systems and the Creator plugin. Android is the initial player target. glTF 2.0 / GLB is the canonical interchange format for 3D scene and asset data. The mission package format, shared schemas, capability definitions, and versioned contracts establish the boundary between creator tooling and the player runtime.

The Creator plugin reuses the Godot editor's viewport, scene hierarchy, inspector, animation tooling, asset import, and physics inspection. This keeps the authoring environment focused on mission composition and platform-specific configuration rather than duplicating general-purpose 3D production tools.

## Skills and engineering knowledge

- **Game and platform architecture:** Separating player identity, simulation systems, capabilities, missions, and presentation.
- **System design:** Defining subsystem ownership, lifecycle boundaries, versioned interfaces, and dependency relationships.
- **Simulation design:** Modeling physical, environmental, physiological, and behavioural systems with authoritative state.
- **Gameplay architecture:** Reusable movement, interaction, inventory, AI, mission objectives, events, and capability composition.
- **Godot and GDScript:** Engine-level architecture, runtime integration, editor tooling, and Android-oriented game design.
- **3D asset pipelines:** glTF/GLB interchange, scene composition, character rigs, animation, materials, and asset integration.
- **Contract and schema design:** Mission package formats, capability APIs, configuration validation, compatibility, and versioning.
- **Isolation and resource management:** Mission-scoped state, controlled capability permissions, execution modes, and device-aware simulation budgets.
- **Mobile performance engineering:** Android constraints, scalable simulation fidelity, rendering considerations, and offline-first operation.
- **Creator experience design:** Editor workflows, mission configuration, validation, testing, and export.

## Project value

ZERO defines a reusable foundation for many distinct simulation-driven experiences. By making simulation systems and capabilities platform-owned, it allows missions to focus on what makes each experience different while preserving consistent character behaviour, physical rules, and runtime guarantees across the ecosystem.

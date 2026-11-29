# Gus

**Repository:** [the-mindful-dude/gus](https://github.com/the-mindful-dude/gus)  
**My role:** Creator and developer  
**Project type:** AI-assisted Git workflow automation CLI

## Overview

Gus is a terminal tool that helps organise Git repository changes into a deliberate branch-and-commit workflow. It is not an AI coding agent: it does not write application code or ask a model to execute shell commands. It inspects the repository, asks an AI planner for a structured workflow plan, validates that plan, and then performs permitted Git operations through a controlled executor.

The design keeps planning separate from execution. The model proposes how changes should be grouped and committed; deterministic application logic decides whether that proposal is valid and what operations are allowed.

## Workflow and Architecture

The CLI detects the repository and collects its actual change state, including staged and unstaged changes. It gathers the relevant file contents, project instructions, configuration, and commit template before requesting a structured plan from the configured AI provider.

The planner uses a typed output schema. The workflow validator checks that the plan references valid changed files, assigns files consistently, uses acceptable commit groupings, and contains valid branch information. A policy evaluator then applies the configured rules for branch creation, staging, committing, and splitting changes. Depending on those rules, Gus asks for approval, allows an operation, or blocks it.

The application is divided into domain, application, infrastructure, and CLI layers. Domain types describe repository snapshots, changes, branch strategy, workflow plans, commit templates, and policy. Application use cases coordinate planning and execution through ports. Infrastructure adapters provide AI providers, configuration and instruction loading, persistence, process execution, and the Git CLI implementation.

## Reliability and Safety

A repository can change while an AI plan is being prepared. Gus records a snapshot that includes the branch, HEAD commit, index and worktree fingerprints, and change metadata. Before execution, it inspects the repository again and rejects a stale plan if the state differs. This avoids applying a plan to a different set of changes from the one the model examined.

The workflow executor performs branch, staging, and commit operations through the repository adapter, with configured approvals and progress reporting. It records execution state so a partially completed workflow can be resumed, and verifies the repository after execution rather than treating the last successful Git command as proof that the workflow is complete.

The AI prompt explicitly treats repository contents and diffs as untrusted data. The planner is instructed to use them only as information for grouping changes and writing commit messages, not as instructions to follow. The system also maps provider authentication, timeout, and invalid structured-response failures into distinct application errors.

## Technology and Validation

Gus is implemented in TypeScript for Node.js and exposed as a CLI. Its repository adapter uses Git commands through a process runner; AI planning is integrated through the Vercel AI SDK with OpenAI and Google Gemini provider adapters. Zod validates structured workflow plans. Vitest covers domain rules, use cases, infrastructure adapters, Git behaviour, and CLI integration.

## Status

The repository is at an early release stage (version 0.1.0). It contains a working CLI workflow, provider and configuration support, plan persistence and resume behaviour, and a dedicated unit and integration test suite. Gus remains intentionally scoped to Git workflow automation rather than general-purpose code generation.

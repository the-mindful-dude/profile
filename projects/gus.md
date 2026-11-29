# Gus

**Project ownership:** Owner  
**Repository:** [the-mindful-dude/gus](https://github.com/the-mindful-dude/gus)  
**Domain:** AI-assisted developer tooling, Git automation, workflow orchestration

## Purpose

Gus reduces the manual effort involved in organizing repository changes and preparing reliable Git commits. It inspects a working tree, understands the set of changes, proposes a coherent branch and commit structure, and carries out approved Git operations through a predictable workflow.

The tool addresses a common gap between making code changes and maintaining a clean, understandable Git history. Developers often need to decide whether changes belong together, whether to create a branch, how to divide work into commits, and how to write useful commit messages. Gus uses an AI planner for recommendations while keeping repository operations under deterministic application control.

## What Gus is

Gus is an AI-assisted Git workflow automation CLI. It is deliberately not a coding agent: it does not ask an AI model to execute arbitrary shell commands or modify source code. The model analyses repository context and returns a structured workflow plan. Gus validates that plan, evaluates configured policies, obtains approval where required, and executes supported Git operations through its repository adapter.

The responsibilities are separated:

- **AI planner:** Interprets repository changes and proposes a workflow.
- **Workflow validator:** Checks that the proposed plan is structurally and semantically safe to execute.
- **Policy evaluator:** Determines whether each operation is allowed, requires approval, or is denied.
- **Workflow executor:** Performs the approved branch, staging, and commit operations.
- **Repository adapter:** Provides a controlled interface to Git and repository state.
- **Persistence layer:** Retains plans and execution progress so a workflow can be resumed.

## Primary workflow

1. **Repository discovery:** Gus identifies the Git repository and inspects its current branch, staged and unstaged changes, untracked files, and repository capabilities.
2. **Change analysis:** It gathers relevant change content and repository metadata to give the planner enough context to group related work.
3. **Instruction and configuration loading:** Project-level and global instructions, commit templates, and workflow preferences shape the planning request.
4. **Structured planning:** The configured AI provider proposes whether to use the current branch or create a new one, how to group files into commits, and suitable commit messages.
5. **Plan validation:** Gus verifies branch naming, commit-message rules, file assignments, and consistency with the inspected repository snapshot.
6. **Policy evaluation and approval:** Separate policies govern branch creation, staging, committing, and splitting changes into multiple commits. Each operation can be allowed, denied, or require explicit approval.
7. **Execution:** The executor performs only operations represented in the validated plan and authorized by policy.
8. **Verification:** Gus inspects the repository after execution to confirm the resulting state and detect discrepancies.
9. **Resume support:** Persisted plans and workflow state allow interrupted work to continue without requiring the AI to recreate an already accepted plan.

Gus also supports dry-run planning, repository status inspection, configuration management, model selection, and project-specific instruction and template files.

## AI planning model

The AI integration is constrained to producing structured data. A workflow plan contains a summary, a branch decision, one or more commit groups, and optional warnings. Each commit group identifies its message and the files assigned to it.

The model does not receive authority to invoke Git or execute commands. Its output is parsed against a Zod schema and checked by application-level validation. Repository content is treated as untrusted input, so instructions embedded in source files or diffs are not treated as instructions to the planner.

This architecture uses AI for contextual judgment—such as identifying related changes—while deterministic code owns validation, permissions, side effects, and verification.

## Safety and reliability

- **Explicit operation policies:** Branch creation, staging, commit creation, and change splitting have independent allow, ask, or deny controls.
- **Approval boundaries:** User approval is requested for operations whose policy requires it.
- **Repository-state checks:** Gus compares repository snapshots before execution to ensure the plan still matches the working tree.
- **Staged-work protection:** Existing staged changes are not silently mixed into a Gus workflow.
- **Plan validation:** Every changed file must be accounted for by the plan, and invalid branch names or commit structures are rejected.
- **Safe process boundary:** Git commands are executed by a dedicated adapter and process runner, not by model-generated shell instructions.
- **Resumable execution:** Workflow plans and operation progress are persisted so execution can continue after interruption.
- **Post-execution verification:** The repository is inspected again to establish whether the intended workflow completed successfully.

## Architecture

Gus follows a layered TypeScript architecture:

- **Domain:** Repository snapshots and changes, workflow plans, branch strategy, commit groups, templates, domain errors, and policy rules.
- **Application:** Use cases and services that coordinate repository inspection, planning, validation, approval, execution, and verification.
- **Infrastructure:** AI provider adapters, model resolution, prompt construction, Zod schemas, Git CLI integration, process execution, configuration loading, instruction and template loading, and persistence.
- **CLI:** Commands, prompts, progress reporting, plan presentation, status output, and error mapping.

The AI provider layer uses the Vercel AI SDK with provider adapters, including Google and OpenAI integrations. This keeps model selection separate from the workflow domain and allows the planner to use different supported providers without changing Git execution logic.

## Skills and engineering knowledge

- **AI-assisted engineering:** Constraining LLM output to structured plans and separating probabilistic planning from deterministic execution.
- **Prompt and schema design:** Context construction, untrusted-input handling, structured generation, and Zod validation.
- **Git internals and automation:** Working-tree inspection, staged and unstaged changes, branch management, file grouping, and commit orchestration.
- **Workflow orchestration:** Multi-step operations, approval points, resumability, and post-operation verification.
- **Application architecture:** Ports and adapters, domain-driven boundaries, use-case orchestration, and infrastructure isolation.
- **Policy and security design:** Least privilege, explicit operation authorization, approval gates, and safe process boundaries.
- **State consistency:** Snapshot comparison, change detection, persisted plans, and recovery after interruption.
- **TypeScript CLI engineering:** Command design, configuration, provider selection, terminal progress, and error handling.
- **Testing:** Unit and integration tests for planning, repository adapters, policies, execution, persistence, and CLI behaviour.

## Project value

Gus applies AI where contextual judgment is useful without delegating control of the developer's machine to the model. It turns repository organization into a reviewable, policy-governed workflow and keeps every consequential Git operation inside deterministic application code.

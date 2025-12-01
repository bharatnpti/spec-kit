# GitHub Spec Kit - Internal Documentation

## Overview

**GitHub Spec Kit** is a comprehensive toolkit for implementing **Spec-Driven Development (SDD)**. It decouples the development methodology from specific tools by providing a standard set of templates, scripts, and agent instructions that work across different AI assistants (Claude, Copilot, etc.) and operating systems (Linux/macOS via Bash, Windows via PowerShell).

The project consists of two main components:
1.  **Specify CLI**: A Python-based bootstrapping tool (`specify`).
2.  **Spec Kit Templates**: The core logic, templates, and scripts that define the SDD workflow, distributed as release assets.

---

## Internal Architecture

### 1. Specify CLI (`src/specify_cli/`)
The CLI is the entry point for the user. Its primary responsibility is **installation and initialization**, not the execution of the SDD workflow itself.

*   **`init` command**:
    *   Checks for required tools (git, specific AI agent CLIs).
    *   Fetches the latest release of the Spec Kit templates from `github/spec-kit` releases.
    *   Downloads a zip file specific to the chosen agent and shell (e.g., `spec-kit-template-claude-sh.zip`).
    *   Extracts the contents into the user's project directory.
    *   Initializes a git repository.
*   **`check` command**: Verifies environment readiness.
*   **`__init__.py`**: Contains all the logic, including the `AGENT_CONFIG` map which defines supported agents (like `claude`, `copilot`, `gemini`) and their installation paths.

### 2. Templates (`templates/`)
This directory contains the "brains" of the operation. These files are packaged and deployed to the user's project.

*   **Commands (`templates/commands/`)**: Contains Markdown files that serve as **System Prompts** for the AI agents. Each file corresponds to a slash command:
    *   `constitution.md` -> `/speckit.constitution`
    *   `specify.md` -> `/speckit.specify`
    *   `clarify.md` -> `/speckit.clarify`
    *   `plan.md` -> `/speckit.plan`
    *   `tasks.md` -> `/speckit.tasks`
    *   `implement.md` -> `/speckit.implement`
    *   `checklist.md` -> `/speckit.checklist`
    *   `analyze.md` -> `/speckit.analyze`

*   **Document Templates**:
    *   `spec-template.md`: Structure for feature specifications (User Stories, Requirements, Success Criteria).
    *   `plan-template.md`: Structure for implementation plans (Technical Context, Data Models, APIs).
    *   `tasks-template.md`: Structure for task lists.
    *   `checklist-template.md`: Structure for quality validation checklists.

### 3. Scripts (`scripts/`)
These are the "arms and legs" of the toolkit. Since AI agents often struggle with precise file system operations or complex logic (like determining the next sequential branch number), these scripts provide reliable execution.

*   **`create-new-feature.sh` / `.ps1`**: Handles feature ID calculation, branch creation, and directory setup.
*   **`update-agent-context.sh` / `.ps1`**: Updates the agent's context window with relevant project files.
*   **`check-prerequisites.sh` / `.ps1`**: Verifies that necessary documents (spec, plan) exist before proceeding to the next phase.

---

## Runtime Flow

### Phase 1: Bootstrap
1.  User runs `specify init --ai claude`.
2.  CLI downloads the template package.
3.  Project structure is created:
    *   `.specify/commands/`: Agent commands.
    *   `.specify/scripts/`: Helper scripts.
    *   `specs/`: Directory for feature specifications.

### Phase 2: Feature Development (The SDD Loop)

The workflow is driven by the user invoking commands within their AI assistant.

#### 1. Specification (`/speckit.specify`)
*   **Trigger**: User types `/speckit.specify "Add user login"`.
*   **Prompt**: Agent loads `.specify/commands/specify.md`.
*   **Action**:
    1.  Agent analyzes the request.
    2.  Agent executes `create-new-feature.sh`.
        *   Script calculates next feature ID (e.g., `001-user-login`).
        *   Script creates git branch `001-user-login`.
        *   Script creates `specs/001-user-login/spec.md`.
    3.  Agent reads `spec-template.md` and fills it based on user input.
    4.  Agent runs a "Quality Check" loop using the checklist template to ensure the spec is high quality.

#### 2. Clarification (`/speckit.clarify`) - *Optional*
*   **Trigger**: User or Agent decides requirements are ambiguous.
*   **Prompt**: Agent loads `.specify/commands/clarify.md`.
*   **Action**: Agent asks structured questions to resolve `[NEEDS CLARIFICATION]` markers in the spec.

#### 3. Planning (`/speckit.plan`)
*   **Trigger**: User types `/speckit.plan`.
*   **Prompt**: Agent loads `.specify/commands/plan.md`.
*   **Action**:
    1.  Agent reads the completed `spec.md`.
    2.  Agent creates `plan.md` using `plan-template.md`.
    3.  Agent architects the solution (files to change, APIs to create) without writing code.
    4.  Agent generates Phase 0 (Research) and Phase 1 (Design) artifacts.

#### 4. Task Breakdown (`/speckit.tasks`)
*   **Trigger**: User types `/speckit.tasks`.
*   **Prompt**: Agent loads `.specify/commands/tasks.md`.
*   **Action**:
    1.  Agent converts the `plan.md` into a checklist of actionable items in `tasks.md`.
    2.  This file serves as a to-do list for the implementation phase.

#### 5. Implementation (`/speckit.implement`)
*   **Trigger**: User types `/speckit.implement`.
*   **Prompt**: Agent loads `.specify/commands/implement.md`.
*   **Action**:
    1.  Agent reads `tasks.md`.
    2.  Agent iteratively implements each task, checking them off as it goes.
    3.  Agent runs tests to verify changes.

---

## Prompts Used

The project uses **Markdown-based Prompt Engineering**. The command files (e.g., `specify.md`) are essentially long, structured prompts that guide the LLM through a specific task.

**Key Components of a Command Prompt:**

1.  **Context & Role**: "You are an expert software architect..." (Implicit in some agents, explicit in others).
2.  **Input Handling**: Captures `$ARGUMENTS` from the slash command.
3.  **Instruction Steps (Outline)**: detailed, numbered steps the agent must follow.
    *   Example: "1. Generate a short name... 2. Run the script... 3. Write the spec..."
4.  **Tool Invocation**: Instructions on how to call the helper scripts using placeholders like `{SCRIPT}`.
    *   Example: `Run {SCRIPT} --json ...`
5.  **Constraints**: Specific rules to prevent hallucinations or bad practices.
    *   Example: "Limit: Maximum 3 [NEEDS CLARIFICATION] markers."
    *   Example: "Do not use implementation details in the spec."
6.  **Quality Assurance**: Self-correction loops defined in the prompt.
    *   Example: The `specify.md` prompt includes a section on generating a checklist and verifying the spec against it *before* finishing.

**Example Prompt Structure (`specify.md`):**

```markdown
---
description: Create feature spec...
---

## User Input
$ARGUMENTS

## Outline
The text the user typed... is the feature description.

1. **Generate concise short name**...
2. **Check for existing branches**...
3. **Run the script {SCRIPT}**...
4. **Follow execution flow**:
    - Parse description
    - Extract concepts
    - ...
5. **Write the specification** to SPEC_FILE...
6. **Specification Quality Validation**:
    - Create Spec Quality Checklist...
    - Run Validation Check...
    - Handle Validation Results...
```

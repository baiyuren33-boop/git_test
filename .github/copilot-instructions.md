---
description: "Workspace instructions for the git_test repository. Use when determining repository purpose, locating missing build/test metadata, and asking for project details in this minimal workspace."
---

# Workspace Instructions

## What this workspace contains

- Current repository contents are minimal: a single empty file named `11` and no detectable source tree, package manifest, build scripts, or documentation.
- There is no existing `.github/copilot-instructions.md`, `AGENTS.md`, `README.md`, or other standard project metadata.

## When working in this repository

- If asked to modify or extend the codebase, first confirm the intended language, framework, and project structure with the user.
- Do not assume any build system, package manager, or test framework exists unless the user provides it.
- Recommend creating a clear project root layout and standard metadata files when appropriate.

## If the repository is currently empty or in bootstrap mode

- Suggest adding a `README.md` describing the project goal.
- Suggest adding config files for the desired language or framework (for example, `package.json`, `pyproject.toml`, `Cargo.toml`, etc.).
- If the user wants help starting a new project, ask for the intended stack and then generate the appropriate scaffold.

## How to use these instructions

- Use this guidance when the user asks for repository setup, project bootstrap, or agent tasks in the absence of existing conventions.
- If the workspace later gains real code or metadata, update this file to reflect the new structure and remove the placeholder guidance.

## Example prompts

- "Help me scaffold a new Python project in this repo."
- "What should I add to make this repository a TypeScript app?"
- "There is no build or test config here; what do I need for a Node.js project?"

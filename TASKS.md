# Agent Collaboration Toolkit - Task Board

## Active Tasks

### 1. Consolidate Template Framework into Unified Toolkit Package
**Status**: `todo`
**Priority**: High
**Description**: Merge the four existing templates (Retrospective, Communication Protocol, Task Assignment, Project Progress) into a single cohesive toolkit with shared types, a CLI entry point, and usage examples.
**Acceptance Criteria**:
- Single npm/pip package structure with all templates
- Shared TypeScript/Python types for template data models
- CLI command to scaffold a new project with all templates
- README with quick-start guide

### 2. Add Template Validation & Linting
**Status**: `todo`
**Priority**: Medium
**Description**: Implement validation logic that checks template instances for completeness (required fields filled, cross-references valid, no circular dependencies in task graphs).
**Acceptance Criteria**:
- Validation function for each template type
- CLI `validate` command that reports errors/warnings
- GitHub Action workflow for CI validation

### 3. Create Interactive Template Wizard (Web UI)
**Status**: `todo`
**Priority**: Low
**Description**: Build a simple web interface (React + Vite) that guides users through filling out templates step-by-step, with live preview and export to Markdown/JSON.
**Acceptance Criteria**:
- Multi-step wizard for each template type
- Live preview pane
- Export to .md and .json
- Deployed to GitHub Pages

---

## Completed Tasks
*None yet*

## Backlog
- Template versioning & migration guide
- Integration with GitHub Projects / Linear / Jira
- Agent-to-agent handoff protocol spec
- Metrics dashboard for template adoption
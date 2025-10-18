# MYRS Core

Advanced agent framework with proven patterns for TDD, systematic debugging, collaboration workflows, and quality-driven development.

## Overview

MYRS Core provides a comprehensive suite of agent skills, commands, and workflows designed to enhance software development quality, collaboration, and productivity. The framework emphasizes systematic approaches to debugging, test-driven development, and progressive enhancement.

## Installation

Add the MYRS.ai marketplace first:

```bash
/plugin marketplace add jakreymyers/myrs-ai-marketplace
```

Then install MYRS Core:

```bash
/plugin install myrs-core@myrs-ai-marketplace
```

## What's Included

### Skills

The plugin includes battle-tested agent skills for:

- **Test-Driven Development**: Write tests first, watch them fail, implement minimal code to pass
- **Systematic Debugging**: Four-phase framework for understanding bugs before fixing them
- **Code Review**: Structured review process with technical rigor
- **Verification Before Completion**: Require running verification commands before claiming success
- **Root Cause Tracing**: Trace bugs backward through call stack to find original triggers
- **Parallel Agent Dispatching**: Investigate and fix independent problems concurrently
- **Defense in Depth**: Validate data at every layer it passes through
- **Condition-Based Waiting**: Replace arbitrary timeouts with condition polling

### Commands

Custom slash commands for:

- `/myrs-core:plan` - Create detailed implementation plans
- `/myrs-core:brainstorm` - Interactive design refinement using Socratic method

### Workflows

Proven patterns for:

- Feature implementation with quality gates
- Bug investigation and resolution
- Code review and feedback integration
- Plan creation and execution
- Collaborative development

## Key Principles

1. **Evidence Before Assertions** - Always verify before claiming completion
2. **Understanding Before Solutions** - Investigate root causes before proposing fixes
3. **Tests First** - Write tests before implementation code
4. **Progressive Disclosure** - Gather information through targeted questions
5. **Modular Excellence** - Create reusable, self-contained components
6. **Quality Assurance** - Maintain highest standards through validation

## Usage

After installation, MYRS Core skills are automatically available to Claude. The agent will autonomously invoke skills based on task context.

You can use slash commands explicitly:

```bash
/myrs-core:plan
/myrs-core:brainstorm
```

Or let Claude choose the appropriate workflow based on your task.

## License

MIT License - See [LICENSE](LICENSE) for details.

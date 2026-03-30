# CLAUDE.md - AI Assistant Guide for Text2BIM

## Project Overview

Text2BIM is a multi-agent LLM framework that converts natural language descriptions into 3D BIM (Building Information Modeling) models. It integrates with Vectorworks (professional CAD/BIM software) and uses Solibri for automated model validation. Based on the research paper: https://arxiv.org/abs/2408.08054

## Tech Stack

- **Primary Language**: Python (runs inside Vectorworks Python environment)
- **LLM Providers**: OpenAI (GPT-4/o1/o4-mini), Anthropic Claude, Google Gemini, Mistral
- **BIM Software**: Vectorworks 2024/2025 (required runtime)
- **Validation**: Solibri Model Checker (Windows-only)
- **Frontend**: Compiled Vue.js web palette plugin (C++/JS, no source editable)
- **IFC Handling**: ifcopenshell

## Repository Structure

```
Text2BIM/
├── tool_agent/                    # Core Python codebase
│   ├── agents.py                  # LLM agent implementations (Claude, OpenAI, Gemini, Mistral)
│   ├── multi_agents_workflow.py   # Multi-agent orchestration and workflow dispatch
│   ├── python_interpreter.py      # Custom safe Python code executor
│   ├── vw_tools_extend.py         # Vectorworks API tool wrappers (walls, windows, slabs, roofs)
│   ├── vs_interface.py            # Web palette backend HTTP endpoints
│   ├── vs.py                      # Vectorworks SDK bindings (AUTO-GENERATED - do not edit)
│   ├── solibri_checker.py         # Solibri validation integration and BCF parsing
│   ├── speech2text.py             # Speech-to-text input support
│   ├── utils.py                   # Utility functions
│   ├── test_code.py               # Debug/test utilities
│   ├── muti_agent_prompt/         # System prompt templates for each agent role
│   │   ├── floor_plan_designer_chat_prompt_few_shots.txt  # Architect agent
│   │   ├── po_chat_prompt_temp.txt                        # Product Owner agent
│   │   ├── coder_chat_prompt_temp.txt                     # Programmer agent
│   │   └── checker_chat_prompt_temp.txt                   # Reviewer agent
│   ├── Ifc_test_data/             # IFC output files
│   └── solibri_data/              # Solibri config and reports
├── web_palette/                   # Vectorworks plugin UI (compiled, not editable)
│   ├── Palette2024/               # Plugin for Vectorworks 2024
│   └── Palette2025/               # Plugin for Vectorworks 2025
├── data/                          # Runtime state and test files
│   ├── state.json                 # Persistent workflow state
│   └── test_env_*.vwx            # Vectorworks test environments
├── requirements.txt               # Python dependencies
└── test_prompt.txt                # 25 evaluation test cases
```

## Architecture

The system uses a 4-agent pipeline:

1. **Architect Agent** (`plan_designer` in agents.py) - Generates floor plans from natural language
2. **Product Owner Agent** - Interprets requirements and provides structured guidance
3. **Programmer Agent** - Generates executable Vectorworks API code using tool wrappers
4. **Reviewer Agent** - Validates output via Solibri and suggests fixes (iterative loop)

**Workflow entry point**: `multi_agents_workflow.py:run_po_coder_agents()`
**Web API entry point**: `vs_interface.py` (HTTP endpoints for the web palette)

## Key Files to Understand

| File | Purpose | Lines |
|------|---------|-------|
| `agents.py` | All LLM provider integrations and agent base classes | ~940 |
| `multi_agents_workflow.py` | Workflow orchestration, tool initialization, state management | ~575 |
| `python_interpreter.py` | Custom Python evaluator with persistent state | ~1,380 |
| `vw_tools_extend.py` | Tool classes wrapping Vectorworks API (CreateWallTool, etc.) | ~1,100 |
| `vs.py` | Auto-generated Vectorworks bindings - **DO NOT EDIT** | ~43,500 |

## Development Setup

1. Install Vectorworks 2024 or 2025 (Windows)
2. Install the web palette plugin from `web_palette/`
3. Install Python dependencies: `pip install -r requirements.txt`
4. Configure LLM API keys (OpenAI, Anthropic, Google, or Mistral)
5. Open a Vectorworks test environment file from `data/`

## Important Conventions

### Code Style
- No linter or formatter is configured; follow existing code style
- Use descriptive variable names matching existing patterns
- Prompt templates live in `tool_agent/muti_agent_prompt/` as `.txt` files

### Git Conventions
- Commit messages: simple imperative statements (e.g., "add web palette support for Vectorworks 2025")
- No semantic versioning or conventional commit prefixes used

### Files to Never Edit
- `tool_agent/vs.py` - Auto-generated Vectorworks SDK bindings
- `web_palette/**/*.vlb` - Compiled C++ plugin binaries
- `web_palette/**/main.js` - Compiled Vue.js frontend

### Dependencies
- Pin versions in `requirements.txt` when adding new dependencies
- The project runs inside Vectorworks' embedded Python, not a standard venv

## Testing

- No automated test framework (no pytest/unittest)
- `test_prompt.txt` contains 25 evaluation scenarios for manual testing
- `test_code.py` provides debug utilities for running code snippets
- Test by running workflows against Vectorworks test environment files (`data/test_env_*.vwx`)

## Build & CI

- No CI/CD pipeline configured
- No build step for Python code (interpreted)
- Web palette plugins are pre-compiled and distributed as binaries

## Licensing

- **Main code**: MIT License (Copyright 2024 dcy0577)
- **Web palette plugin**: Separate proprietary EULA (compiled binary only)

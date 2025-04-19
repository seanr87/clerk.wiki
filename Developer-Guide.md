A modular Python project

## Core Modules

- `main.py`: Entry point for running the pipeline
- `parser/`: Handles LLM interaction and output parsing
- `github_api/`: Sends tasks to GitHub as Issues
- `transcripts/`: Stores input files (raw or preprocessed)
- `utils/`: Logging, validation, helpers

## Design Principles

- Each module should be testable in isolation
- All logic should be configuration-driven
- Logging is centralized for transparency

# Agent Guidelines for Spacdr Repository

## Project Type

Data-only repository containing JSON configuration files (architecture patterns, tutorial flashcards).

## Build/Test Commands

No build system, linter, or test suite configured. This is a static data repository.

## Code Style Guidelines

### JSON Files

- Use 2-space indentation
- Use double quotes for all strings
- Follow existing schema structure in each file type

### Data Files

- Keep JSON valid and well-formed
- Maintain consistent naming conventions (snake_case for keys)
- Document schema changes when modifying file structure

## Key Principles

1. Preserve existing JSON schema structure
2. Maintain consistency with existing entries
3. No external dependencies or build steps required
4. Treat JSON files as structured data, not code

## Note

For agentic operations: This is not a compiled/interpreted codebase. Any modifications should validate JSON syntax and maintain schema consistency.

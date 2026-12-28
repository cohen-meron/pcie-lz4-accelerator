# Coding Conventions

These conventions apply across all repositories in the PCIe LZ4
Accelerator project.

## General

- UTF-8 encoding.
- LF line endings.
- No trailing whitespace.
- Files must end with a newline.
- Maximum line length: 100 characters.
- Prefer shorter lines where readability benefits.
- Use descriptive names.
- Avoid unnecessary abbreviations.
- Comments should explain intent, constraints, and non-obvious behavior.

## C

Applies to the QEMU device, Linux driver, and shared headers.

- Follow Linux kernel coding style as the baseline.
- Use tabs for indentation (8-column tab stops).
- Opening braces follow the Linux kernel style.
- Use snake_case for functions and variables.
- Use UPPER_SNAKE_CASE for macros and constants.
- Use include guards in header files.
- Use fixed-width types for hardware interface structures.
- Avoid compiler-specific extensions unless necessary.

## C++

Applies to the native userspace application.

- C++17.
- Four spaces for indentation.
- Opening braces on the same line.
- Use snake_case for functions and variables.
- Use PascalCase for classes and types.
- Use RAII and standard library facilities where appropriate.
- Follow Google C++ Style as a baseline.

## Python

Applies to integration tests and benchmarks.

- Follow PEP 8.
- Four spaces for indentation.
- Use snake_case for functions and variables.
- Use PascalCase for classes.
- Add type hints where useful.

## Formatting and Static Checks

Automated checks will be introduced through Issue #3.

- checkpatch.pl for Linux kernel driver patches.
- clang-format for C and C++ formatting.
- Ruff for Python linting and formatting.
- Automated trailing-whitespace and line-length checks.
- Compiler warnings treated as errors where practical.

## Enforcement

- Developers should run local checks before committing.
- GitHub Actions CI will run the required checks on pushes and pull requests.
- Required CI checks must pass before merging.
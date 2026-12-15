# Overview
This project provides an interactive and standardized process for deploying both new and existing network switches.
The goal is to automate common installation and configuration tasks while handling most standard scenarios and edge cases automatically. This reduces manual work, minimizes dependencies on individual knowledge, and simplifies operations by consolidating frequently used functionality.  
The script also reduces uncertainty by automatically handling model-specific differences and suppressing errors caused by unsupported features on certain switch models.

All credentials and cryptographic keys are retrieved from Passbolt through its API. No sensitive information is stored locally on disk.

The script integrates with several supporting systems through their APIs.  
It validates user input, configuration files, and the physical characteristics of supported switch models. Some functionality relies on SecureCRT specific integrations, making SecureCRT a required dependency.  
JSON files are used to store settings, network information, and supported switch model definitions. This allows changes to be made without modifying the source code.  
Asset information is retrieved from an exported Excel file generated from the asset management system.

# Design principles
Development has followed the following principles:

- Selected parts of the script can be freely distributed outside the municipality through platforms such as GitHub.
- No Kungsbacka-specific settings or configuration data are exposed in the code.
- The script runs on Windows and is designed to support additional operating systems in the future.
- Current Python coding best practices should be followed.
- Documentation should be clear and descriptive.
- Use of global variables should be kept to a minimum.
- Functions should be self-contained and reusable whenever possible.
- Avoid overly complex or obscure Python idioms that reduce readability.

# Architectural considerations

The script is designed to operate within the SecureCRT Python scripting environment. This introduces certain technical constraints that require intentional deviations from conventional Python application architecture and coding practices.

## Single-file architecture

The script is maintained as a single Python file due to limitations encountered when attempting to share SecureCRT-provided runtime objects and functionality across separate Python modules.

To maintain readability and separation of concerns, functionality is logically organized through function naming conventions and dedicated functions for individual systems and operations.

The single-file architecture also simplifies distribution, version management, and execution through SecureCRT.

## Local imports

Python modules are intentionally imported within functions where required.

This approach provides the following benefits:

- Reduced application startup time.
- Deferred loading of dependencies.
- Support for dynamic dependency verification and installation.
- Explicit visibility of function-specific dependencies.
- Improved portability and reuse of individual functions.

This is an intentional deviation from conventional PEP 8 import placement recommendations.

## SecureCRT terminal communication

SecureCRT terminal communication requires careful handling of synchronization, output buffers, command execution and timing.

Combinations of `Send()`, `WaitForString()`, `ReadString()` and `Sleep()` are intentional and have been developed and empirically validated over several years to accommodate differences between device models, operating system versions and connection types.

Seemingly redundant wait operations or delays must not be removed without functional testing, as doing so may result in incomplete terminal output, synchronization issues or unexpected device behavior.

## Development priorities

Development and maintenance prioritize the following characteristics:

1. Operational reliability.
2. Predictable device behavior.
3. Compatibility with supported network equipment.
4. Maintainability and readability.
5. Ease of distribution and execution.
6. Compliance with Python coding conventions where technically appropriate.

Deviations from conventional coding practices are accepted when justified by technical constraints or operational requirements.

# Requirements
The script is written in Python and is intended to be executed through SecureCRT.


# Usage
Python dependencies are checked and updated once per month to minimize startup time. Missing modules are installed automatically when required. The script can also download locally stored key files if they are missing.

The script is started from SecureCRT's **Script** menu. Once launched, the user selects the desired option from the interactive menu.
The script can also be executed from SecureCRT's **Button Bar**. In this mode, a specific function can be started directly by passing the corresponding option as an argument.

# Documentation
## Code validation
The source code contains references to [regexr.com](https://regexr.com/) for regular expression examples and testing. Additional documentation is included throughout the codebase.
Code quality is verified using:
- Pylint - Code quality
- Mypy - Type control
- Bandit - Security analysis

## Code comments

Comments are used to improve readability, maintainability and knowledge transfer between developers.

The following principles apply:

- Explain the reasoning behind an implementation when it is not immediately apparent from the code.
- Document platform-specific limitations, compatibility requirements and workarounds.
- Explain non-obvious timing values, thresholds and version dependencies.
- Use comments to identify logical sections within larger functions and configuration workflows.
- Avoid comments that merely repeat self-explanatory code.
- Ensure that comments accurately reflect the current implementation.
- Explain why static analysis warnings are intentionally suppressed.
- Use NOTE, WORKAROUND, WARNING, TODO and FIXME where appropriate.
- Avoid retaining commented-out code unless there is a documented reason for doing so.
- Write comments in clear and concise English.

Operational experience and technical design decisions that cannot easily be derived from the source code should be documented close to the relevant implementation.

## Docstrings

All functions should include a docstring describing their purpose and expected behavior.

The following principles apply:

- Use clear and concise English.
- Use imperative wording and terminate summary statements with a period.
- Describe the purpose of the function rather than repeating its implementation.
- Use single-line docstrings for straightforward functions.
- Use multiline docstrings when additional information is required.
- Document non-obvious arguments, return values and status codes.
- Document prerequisites, global state dependencies and significant side effects.
- Distinguish between initiating an operation and verifying its completion.
- Explicitly document operations that modify external systems, handle sensitive information or perform destructive actions.
- Ensure that docstrings accurately describe the current implementation.

### Menu functions

Menu functions use structured docstrings containing runtime metadata.

The first five lines must contain the menu title and the space, ending, hidden and permission properties in their expected order.

Additional documentation may be appended after the metadata without affecting menu discovery.

### Module docstring

The module docstring contains application identification and version information used at runtime. Its required fields and formatting must be preserved.

## Error handling

Error handling is designed to provide predictable behavior and operational reliability.

The following principles apply:

- Handle expected operational failures through explicit return values.
- Catch specific exceptions where meaningful recovery or error reporting is possible.
- Do not silently suppress unexpected programming errors.
- Use finally blocks or context managers to restore resources when operations fail.
- Validate API response structures before accessing returned data.
- Validate the outcome of an operation before reporting success.
- Distinguish between failed operations and operations whose outcome could not be verified.
- Apply appropriate timeouts to operations that may otherwise wait indefinitely.
- Only retry operations when retrying is appropriate and safe.
- Report partially completed operations and identify remaining manual actions.
- Preserve existing files when writing replacement configuration data.
- Avoid automatic rollback when the actual state of an external system is uncertain.
- Prevent sensitive information from being exposed through error messages and logs.

SecureCRT-specific terminal communication and timing workarounds must be preserved unless alternative implementations have been validated through practical testing.

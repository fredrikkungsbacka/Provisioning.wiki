# Development guidelines

## Overview

These guidelines define the development and maintenance practices for the Cisco Provisioning Script.

Their purpose is to ensure consistent code quality, operational reliability, security, readability and long-term maintainability.

Established Python development practices should be followed where technically appropriate. Intentional deviations are accepted when justified by architectural constraints, compatibility requirements or operational experience.

Refer to [Architecture](Architecture) for information about the application's architectural decisions and technical limitations.

## Python coding standards

The following Python standards provide the foundation for application development:

| Standard | Purpose |
|---|---|
| [PEP 8](https://peps.python.org/pep-0008/) | Python coding conventions and source code formatting. |
| [PEP 257](https://peps.python.org/pep-0257/) | Docstring conventions. |
| [PEP 484](https://peps.python.org/pep-0484/) | Type hints and static type checking. |

These standards should be applied in combination with the project-specific conventions described on this page.

### Project-specific conventions

The following conventions apply to the application:

| Convention | Requirement |
|---|---|
| Indentation | Two spaces per indentation level. |
| Language | English for source code, comments, docstrings and user-facing application messages. |
| Function names | Lowercase names using underscores and relevant functional prefixes. |
| Variable names | Descriptive lowercase names using underscores. |
| Constants | Uppercase names using underscores. |
| Imports | Local imports within functions where appropriate. |
| Type annotations | Explicit annotations for function parameters and return values. |
| Docstrings | Required for all functions. |
| Architecture | Single Python source file. |

Project-specific conventions take precedence over general Python coding recommendations where explicit differences exist.

Two-space indentation, local imports and the single-file architecture are intentional project conventions rather than temporary deviations.

Changes to these conventions should be evaluated as architectural decisions rather than introduced through individual code changes.

Refer to [Architecture](Architecture) for the rationale behind these conventions.

## Code readability

Source code should be written to support independent understanding, maintenance and further development.

The following principles apply:

- Use descriptive names for functions, variables and parameters.
- Prefer explicit and understandable implementations.
- Avoid unnecessarily complex expressions.
- Avoid obscure Python idioms that reduce readability.
- Divide complex functionality into clearly defined logical sections.
- Minimize unnecessary nesting.
- Avoid duplicated implementation.
- Remove unused variables, imports and obsolete functionality.
- Preserve established naming and formatting conventions.

Concise code is desirable when it improves readability without reducing clarity or operational reliability.

## Function design

Functions should have clearly defined responsibilities and predictable behavior.

Where practical, functions should:

- Perform a clearly defined task.
- Receive required information through explicit parameters.
- Return meaningful and consistent results.
- Minimize dependencies on global state.
- Avoid unnecessary side effects.
- Reuse existing functionality.
- Be independently understandable and maintainable.

Complex operational workflows may require larger coordinating functions. Such functions should delegate reusable or system-specific functionality to dedicated functions where appropriate.

Functions should not be divided solely to satisfy arbitrary static analysis thresholds if doing so reduces readability or makes operational behavior more difficult to understand.

### Function naming

Function names should indicate their purpose and functional association.

Established prefixes should be preserved when adding functionality related to existing systems or functional areas.

Examples of functional naming conventions include:

| Prefix | Functional association |
|---|---|
| `crt_` | SecureCRT functionality and user interaction. |
| `mainmenu` | User-initiated operational entry points. |
| `ise_` | Cisco Identity Services Engine integration. |
| `dna_` | Cisco Catalyst Center integration. |
| `sol_` | SolarWinds integration. |
| `ps_` | PowerShell-related functionality. |
| `dns_` | DNS-related functionality. |
| `pb2_` | Passbolt authentication and credential management. |
| `get_` | Retrieval and identification of information. |

New prefixes should only be introduced when they represent a clearly defined functional area.

### Parameters and return values

Function parameters should be explicitly defined and named according to their purpose.

Return values should be consistent across all execution paths.

Avoid returning unrelated data types from different execution paths unless the behavior is intentional, documented and reflected in the return type annotation.

Where appropriate, distinguish between:

- Successful execution.
- Expected operational failure.
- Unavailable information.
- User cancellation.
- Unexpected programming errors.

The meaning of non-obvious return values and status codes must be documented.

## Type annotations

Type annotations are used to improve readability, document function interfaces and support static type checking.

Function parameters and return values should be explicitly annotated.

```python
def normalize_hostname(hostname: str) -> str:
  """Normalize a device hostname."""
  return hostname.strip().lower()
```

Functions that do not return a value should explicitly use `None` as their return type.

```python
def display_status(message: str) -> None:
  """Display an operational status message."""
  print(message)
```

### Optional values

Optional values should be explicitly represented in type annotations.

```python
def normalize_hostname(hostname: str | None) -> str | None:
  """Normalize a hostname when available."""
  if hostname is None:
    return None

  return hostname.strip().lower()
```

### Collections

Collection types should include their expected element types where practical.

```python
hostnames: list[str] = []
device_status: dict[str, bool] = {}
```

Avoid unnecessarily broad annotations when the expected data structure is known.

### Structured data

Structured types such as `TypedDict` should be considered when dictionaries have a defined set of properties.

```python
from typing import TypedDict


class DeviceInfo(TypedDict):
  hostname: str
  ip_address: str
  reachable: bool
```

This improves documentation of expected data structures and allows static analysis to identify incorrect property names and incompatible values.

### Dynamic and external data

Data retrieved from external APIs, configuration files and SecureCRT runtime objects may not have complete or reliable type information.

Such data should be validated before use.

The following principles apply:

- Avoid unnecessary use of `Any`.
- Use explicit type narrowing where appropriate.
- Validate optional values before accessing them.
- Use `cast()` only when the expected type is established.
- Do not use type annotations as a replacement for runtime validation.

Type annotations must accurately describe actual function behavior rather than suppress static analysis findings.

## Static code analysis

Static code analysis is used to identify potential defects, maintain consistent code quality and improve security.

The following tools are used:

| Tool | Purpose |
|---|---|
| Pylint | Code quality, coding conventions and potential programming errors. |
| Mypy | Static type checking and validation of type annotations. |
| Bandit | Identification of common security issues in Python source code. |

### Pylint

Pylint is used to identify:

- Potential programming errors.
- Undefined or unused variables.
- Unused imports.
- Inconsistent naming conventions.
- Unnecessarily complex implementations.
- Duplicated code.
- Potentially problematic exception handling.
- Deviations from configured coding conventions.

Project-specific Pylint settings should be maintained in `.pylintrc`.

Configured thresholds should reflect the application's architectural constraints and established development conventions.

### Mypy

Mypy is used to verify type consistency and identify potential errors associated with incompatible data types.

Particular attention should be given to:

- Function parameter types.
- Function return types.
- Optional values.
- Dictionary and collection types.
- External API responses.
- Dynamic runtime objects.
- Type consistency across execution paths.

Type checking errors should normally be resolved by improving the implementation or its type annotations.

### Bandit

Bandit is used to identify common security-related programming patterns.

Particular attention should be given to findings involving:

- Hardcoded credentials.
- Insecure communication.
- Disabled certificate validation.
- Unsafe command execution.
- Insecure temporary files.
- Cryptographic operations.
- Unsafe handling of external input.

Bandit findings must be evaluated in their actual operational context.

Successful Bandit analysis does not establish that the application is free from security vulnerabilities.

### Running static analysis

Static analysis can be performed from the application source directory using the following commands:

```cmd
python -m pylint provisioning.py
python -m mypy provisioning.py
python -m bandit provisioning.py
```

Applicable project-specific configuration must be used when performing static analysis.

### Suppression of findings

Static analysis findings may be suppressed when technically justified.

Suppressions should:

- Apply to the smallest practical scope.
- Identify the specific warning being suppressed.
- Include an explanation where the reason is not immediately apparent.
- Be reconsidered when the affected implementation changes.

Warnings must not be suppressed solely to achieve a clean analysis result.

Intentional deviations related to SecureCRT runtime objects, local imports or established terminal communication mechanisms must be evaluated in the context of the application's architecture.

Static analysis complements, but does not replace, practical functional testing.

### Interpretation of findings

Static analysis tools provide complementary perspectives on application quality.

| Tool | Primary focus |
|---|---|
| Pylint | Code quality, maintainability and potential programming errors. |
| Mypy | Type consistency and correctness of function interfaces. |
| Bandit | Potential security-related programming patterns. |

Findings should be evaluated according to their actual technical and operational consequences.

A clean static analysis result or a maximum Pylint score must not take precedence over operational reliability, security or established compatibility requirements.

Changes introduced to resolve static analysis findings must preserve intended application behavior.

## Regular expressions

Regular expressions are used throughout the application for input validation, data extraction and interpretation of network device output.

Regular expressions should be written with readability, accuracy and maintainability in mind.

The following principles apply:

- Use raw strings for regular expression patterns where appropriate.
- Use descriptive variable names for complex patterns.
- Use `re.fullmatch()` when validating an entire input value.
- Use `re.search()` when locating a pattern within a larger string.
- Use named capture groups where they improve readability.
- Avoid unnecessarily complex expressions.
- Document non-obvious matching behavior.
- Consider differences in device output between models and software versions.
- Validate patterns against both expected and unexpected input.
- Consider performance implications when processing large or untrusted input.

Complex patterns may be divided into logical sections using `re.VERBOSE` where appropriate.

### Development and testing

[RegExr](https://regexr.com/) may be used to support the development, testing and maintenance of regular expressions.

References to relevant RegExr examples may be included in the source code.

Regular expressions must also be validated using Python's own regular expression engine, as behavior may differ between implementations.

Sensitive device output, configuration data or other protected information must not be submitted to unauthorized external regular expression testing services.

Refer to [References](References) for additional resources.

## Code comments

Comments are used to improve readability, maintainability and knowledge transfer between developers.

Comments should primarily explain why an implementation exists rather than repeat what the code does.

The following principles apply:

- Explain non-obvious technical decisions.
- Document platform-specific limitations.
- Document compatibility requirements and workarounds.
- Explain timing values, thresholds and other non-obvious constants.
- Identify logical sections within larger functions and operational workflows.
- Explain intentional deviations from established coding practices.
- Explain why static analysis warnings are intentionally suppressed.
- Avoid comments that merely repeat self-explanatory code.
- Avoid retaining commented-out code unless there is a documented reason.
- Ensure that comments accurately reflect the current implementation.
- Write comments in clear and concise English.

### Comment markers

The following comment markers should be used where appropriate:

| Marker | Purpose |
|---|---|
| `NOTE` | Additional context or important implementation details. |
| `WORKAROUND` | An intentional solution to a known technical limitation or compatibility issue. |
| `WARNING` | Potentially hazardous behavior or significant operational consequences. |
| `TODO` | Planned improvements or functionality that remains to be implemented. |
| `FIXME` | Known defects or implementations that require correction. |

Example:

```python
# WORKAROUND: Allow the device to complete internal processing
# before transmitting the next command.
```

Operational experience and technical design decisions that cannot easily be derived from the source code should be documented close to the relevant implementation.

## Docstrings

All functions should include a docstring describing their purpose and expected behavior.

Docstrings should follow these principles:

- Use clear and concise English.
- Use imperative wording.
- Terminate summary statements with a period.
- Describe the purpose of the function rather than repeating its implementation.
- Use single-line docstrings for straightforward functions.
- Use multiline docstrings when additional information is required.
- Document non-obvious arguments, return values and status codes.
- Document prerequisites and dependencies on global state.
- Document significant side effects.
- Distinguish between initiating an operation and verifying its completion.
- Explicitly document operations that modify external systems, handle sensitive information or perform destructive actions.
- Ensure that docstrings accurately describe the current implementation.

### Single-line docstrings

Use single-line docstrings when the purpose and behavior of a function can be described concisely.

```python
def normalize_hostname(hostname: str) -> str:
  """Normalize a device hostname."""
  return hostname.strip().lower()
```

### Multiline docstrings

Use multiline docstrings when additional information is required to understand the function's behavior.

```python
def validate_vlan_id(vlan_id: int) -> bool:
  """Validate a VLAN identifier.

  Return True if the identifier is within the supported
  VLAN identifier range. This does not verify whether
  the VLAN is configured on a network device.
  """
  return 1 <= vlan_id <= 4094
```

Multiline docstrings should provide meaningful information without unnecessarily duplicating type annotations or implementation details.

### Menu functions

Menu functions use structured docstrings containing metadata that is interpreted at runtime.

Menu functions must use the `mainmenu` prefix followed by a numeric operation identifier consisting of one to three digits.

Each operation identifier must be unique.

Leading zeros should be avoided.

The operation identifier is used for menu discovery and direct execution through SecureCRT script arguments.

The first five content lines must contain the following information in the specified order:

1. Menu title.
2. `space`
3. `ending`
4. `hidden`
5. `permission`

The following example illustrates the required structure:

```python
def mainmenu999() -> None:
  """Example operation
  space: False
  ending: False
  hidden: True
  permission: developer

  Additional documentation describing the operation.
  """
  return None
```

| Property | Purpose |
|---|---|
| Menu title | Descriptive title displayed in the main menu. |
| `space` | Controls visual separation between menu entries. |
| `ending` | Determines whether the main menu execution loop terminates after execution. |
| `hidden` | Determines whether the operation is displayed in the main menu. |
| `permission` | Defines the single authorization group required to execute the operation. |

The `permission` property must contain a single authorization group identifier corresponding to the centralized user group configuration.

The `hidden` property controls menu visibility and must not be used as a substitute for authorization.

The required metadata format must be preserved to ensure correct menu discovery, layout, visibility and execution behavior.

Additional documentation may be appended after the metadata without affecting menu discovery.

The menu title is a user-facing label and is therefore exempt from the conventional imperative wording and punctuation requirements applied to ordinary docstrings.

> [!IMPORTANT]
> Menu function docstrings are part of the application's runtime configuration. Changes to their structure may affect application behavior.

### Module docstring

The module docstring contains application identification and version information used at runtime.

Its required fields, ordering and formatting must be preserved.

Changes to the module docstring must consider any functionality that depends on its contents.

## Error handling

Error handling is designed to provide predictable behavior, meaningful feedback and operational reliability.

### Input and response validation

The following principles apply:

- Validate user input before initiating operations.
- Validate configuration data before use.
- Validate API response structures before accessing returned data.
- Validate device responses where the outcome of an operation depends on them.
- Validate file contents where incorrect data may affect operational behavior.
- Distinguish between invalid input, operational failures and unexpected programming errors.

Validation should be performed at an appropriate point in the operational workflow.

Repeated validation of previously verified information should be avoided unless the information may have changed or the additional validation serves a specific purpose.

### Exception handling

The following principles apply:

- Handle expected operational failures through explicit return values where appropriate.
- Catch specific exceptions when meaningful recovery or error reporting is possible.
- Do not silently suppress unexpected programming errors.
- Preserve relevant exception information for troubleshooting.
- Use `finally` blocks or context managers to release resources and restore temporary state.
- Apply appropriate timeouts to operations that may otherwise wait indefinitely.
- Retry operations only when retrying is appropriate and safe.

Avoid broad exception handling unless it serves a clearly defined purpose, such as top-level error reporting or resource cleanup.

### Operational integrity

Operations that modify network devices or external systems require particular consideration.

The following principles apply:

- Verify the outcome of an operation before reporting success.
- Distinguish between failed operations and operations whose outcome could not be verified.
- Report partially completed operations.
- Identify remaining manual actions.
- Preserve existing files when writing replacement configuration data.
- Avoid automatic rollback when the actual state of an external system is uncertain.
- Consider the consequences of repeating operations that modify external systems.

An API response indicating successful acceptance of a request does not necessarily establish that the requested change has been completed.

### Security

Error messages, exception handling and diagnostic output must not expose credentials, authentication tokens, private keys or other protected information.

Refer to [Information security](Information-security) for applicable security principles and information handling requirements.

## SecureCRT-specific development

Changes involving SecureCRT runtime objects, terminal communication, session management or synchronization must consider the application's established architectural constraints.

Established timing and synchronization mechanisms must not be modified solely to satisfy stylistic preferences or static analysis recommendations.

Non-obvious timing requirements and compatibility workarounds should be documented close to the implementation.

Refer to [Architecture](Architecture) for architectural decisions and [Testing and validation](Testing-and-validation) for practical validation requirements.

## Dependency management

Third-party Python dependencies should be introduced only when they provide a clear technical or operational benefit.

Before introducing a dependency, consider:

- Whether equivalent functionality exists in the Python standard library.
- Maintenance status and availability.
- Security implications.
- Licensing requirements.
- Compatibility with the supported execution environment.
- Additional transitive dependencies.
- Impact on application initialization and distribution.

Required third-party packages must be defined in the centralized dependency configuration in `settings.json`.

Dependencies should be assigned to the appropriate user groups according to their intended functionality.

Packages required by all users should be assigned to the common dependency group.

Development-specific dependencies should remain separate from ordinary operational dependencies.

Changes to imported third-party packages must be accompanied by corresponding updates to the dependency configuration.

Refer to [Configuration files](Configuration-files) for dependency configuration and [Requirements](Requirements) for runtime prerequisites.

Dependencies should not be added solely to replace straightforward and maintainable implementations.

Obsolete dependencies should be removed when they are no longer required.

## Secure development

Security must be considered throughout application development and maintenance.

Developers must evaluate the security implications of changes affecting:

- Authentication and authorization.
- Credential retrieval and processing.
- External system communication.
- User input and external data.
- Command execution.
- File handling and temporary resources.
- Logging and diagnostic output.
- Cryptographic operations.
- Third-party dependencies.

Security-related design decisions and intentional deviations must be documented with their technical rationale and associated limitations.

Changes affecting established security mechanisms require appropriate validation before operational distribution.

Application-specific security requirements and risks are maintained in [Information security](Information-security).

Refer to [Credential management](Credential-management) for credential handling and [Testing and validation](Testing-and-validation) for security-related validation.

## Code review

Changes should be reviewed before being introduced into the operational application.

Code review should consider:

- Functional correctness.
- Operational reliability.
- Security implications.
- Readability and maintainability.
- Type consistency.
- Error handling.
- Compatibility with existing functionality.
- Configuration and dependency changes.
- Potential operational side effects.
- Documentation accuracy.

Particular attention should be given to changes affecting authentication, terminal communication, destructive operations and operations involving multiple infrastructure systems.

Changes should be limited to a clearly defined purpose where practical.

Unrelated refactoring should be avoided when it makes functional changes more difficult to review or validate.

## Development workflow

Application changes should follow a consistent development workflow:

1. Identify the required change and affected functionality.
2. Review existing reusable functions and architectural constraints.
3. Implement the change according to established coding conventions.
4. Update relevant comments and docstrings.
5. Perform applicable static analysis.
6. Perform functional and regression testing.
7. Update affected documentation.
8. Prepare the change for release.

Refer to [Testing and validation](Testing-and-validation) and [Release management](Release-management) for subsequent validation and release activities.

## Documentation maintenance

Documentation must be maintained alongside application development.

Changes affecting functionality, prerequisites, configuration, dependencies or operational behavior must be reflected in the relevant documentation.

Different documentation mechanisms serve different purposes.

| Documentation mechanism | Primary purpose |
|---|---|
| Source code comments | Explain implementation decisions, workarounds and non-obvious behavior. |
| Function docstrings | Describe function purpose, interfaces, expected behavior and significant side effects. |
| GitHub Wiki | Describe architecture, operational procedures, development conventions and technical considerations. |
| Changelog | Record significant application changes. |
| Configuration files | Define environment-specific configuration and operational parameters. |

Information should be maintained in its authoritative location rather than unnecessarily duplicated.

Refer to the documentation principles and authoritative sources defined on [Home](Home).

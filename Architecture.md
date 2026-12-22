# Architecture

## Overview

The Cisco Provisioning Script is designed as an integrated operational application running within the SecureCRT Python scripting environment.

The architecture combines standardized operational workflows, device communication, infrastructure system integrations, centralized credential management and external configuration.

Architectural decisions are primarily driven by operational reliability, security, compatibility and long-term maintainability.

The SecureCRT execution environment introduces technical constraints that require intentional deviations from conventional Python application architecture and coding practices.

Such deviations are accepted when justified by platform limitations, compatibility requirements or operational experience.

## Logical architecture

Although the application is maintained as a single Python source file, its functionality is logically separated into distinct functional areas.

| Functional area | Responsibility |
|---|---|
| Application initialization | Environment verification, configuration loading and dependency management. |
| User interface | Menus, dialogs, user input, confirmations and operational feedback. |
| Authorization | Determination of available and permitted operations. |
| Operational workflows | Coordination and execution of individual network management operations. |
| Device communication | Serial console and SSH communication through SecureCRT. |
| Infrastructure integrations | Communication with supporting infrastructure systems. |
| Credential management | Authentication, credential retrieval and offline credential access. |
| Configuration management | Access to user-specific and shared configuration data. |
| Utility functions | Reusable functionality supporting multiple operational areas. |

This logical separation supports maintainability and reuse without requiring physical separation into individual Python modules.

## Execution environment

The application is designed to operate within SecureCRT rather than as a standalone Python application.

SecureCRT provides access to runtime objects and functionality required for:

- Terminal communication.
- Serial console and SSH connectivity.
- Session and tab management.
- Command execution and response processing.
- Session logging.
- Integration with the SecureCRT user interface.

The application depends on these capabilities for a significant portion of its operational functionality.

Functionality that does not depend on SecureCRT-specific runtime objects should, where practical, remain independent of the execution environment.

This supports reuse of individual functions and potential future distribution of selected application components.

## Single-file architecture

The application is intentionally maintained as a single Python source file.

This architectural decision originates from limitations encountered when attempting to share SecureCRT-provided runtime objects and functionality across separate Python modules.

Conventional modular application architecture is therefore not directly applicable without addressing the underlying runtime constraints.

### Logical organization

To maintain readability and separation of concerns, functionality is organized through:

- Consistent function naming conventions.
- Dedicated functions for individual systems and integrations.
- Reusable utility functions.
- Clearly defined operational workflows.
- Separate menu functions serving as entry points for user-initiated operations.
- External configuration files.
- Structured documentation and source code comments.

Functions should have clearly defined responsibilities and minimize unnecessary dependencies on unrelated functionality.

### Benefits

The single-file architecture provides several practical benefits:

- Simplified distribution of the application.
- Simplified source code version management.
- Reduced complexity when executing the application through SecureCRT.
- Reduced risk of distributing incompatible versions of individual application modules.
- Direct access to required SecureCRT runtime functionality.

### Trade-offs

The single-file architecture also introduces challenges:

- Increased source file size as functionality expands.
- Greater importance of consistent function naming and logical organization.
- Increased risk of unintended dependencies between functions.
- Reduced physical separation between functional areas.
- Greater reliance on development conventions to maintain readability.

These challenges should be addressed through logical organization, encapsulation, documentation and reusable functions.

> [!IMPORTANT]
> The single-file architecture is an intentional technical decision. Physical separation into multiple Python modules should not be introduced without first addressing the underlying SecureCRT runtime limitations and validating the resulting application behavior.

## Function organization

Functions should be organized according to their responsibilities and the systems or functional areas they represent.

The naming of functions should provide an indication of their purpose and functional association.

Where practical, operational workflows should reuse existing functions rather than duplicate system-specific or technical implementations.

### Separation of responsibilities

The following principles apply:

- Menu functions should coordinate operational workflows.
- Integration functions should encapsulate communication with individual infrastructure systems.
- Device communication functions should encapsulate SecureCRT-specific terminal interaction.
- Utility functions should provide reusable and clearly defined functionality.
- User interface functions should provide consistent interaction and feedback.
- Configuration-related functions should separate configuration handling from operational logic.

This separation reduces duplication and limits the impact of changes to individual functional areas.

### Encapsulation and shared state

The use of global variables and shared mutable state should be minimized.

Functions should receive required information through explicit arguments and return relevant results whenever practical.

Shared state may be necessary for application-wide configuration, runtime information, session management and authentication.

Where shared state is required:

- Its purpose should be clearly defined.
- Dependencies should be documented.
- Unnecessary modification should be avoided.
- Significant side effects should be identifiable.
- Temporary state should be restored when appropriate.

The objective is to maintain predictable function behavior within the constraints of the execution environment.

## Local imports

Python modules are intentionally imported within the functions that require them rather than exclusively at module level.

This is an intentional deviation from conventional PEP 8 import placement recommendations.

### Rationale

Local imports provide several architectural and operational benefits:

- Reduced application startup time.
- Deferred loading of dependencies.
- Support for dynamic dependency verification and installation.
- Explicit visibility of function-specific dependencies.
- Improved portability and reuse of individual functions.
- Reduced loading of dependencies unrelated to the selected operation.

This approach is particularly relevant because the application provides a wide range of functionality, while an individual execution may only require a limited subset of its dependencies.

### Dependency availability

The application manages its required third-party Python packages dynamically.

Importing dependencies only when required allows dependency verification and installation to take place before the corresponding functionality is executed.

### Performance considerations

Python normally caches imported modules during execution.

Repeated local imports therefore do not normally cause the complete module to be loaded again.

However, local imports should still be used deliberately and should not introduce unnecessary complexity or obscure dependency relationships.

> [!NOTE]
> Local imports are an established architectural convention within the application. Static analysis recommendations to move imports to module level should be evaluated against the application's dependency management and execution model.

## Application initialization

Application initialization prepares the execution environment before operational functionality is made available.

Initialization responsibilities include:

- Verification of the operating environment.
- Verification of required application files.
- Loading of application configuration.
- Verification and maintenance of Python dependencies.
- Establishment of user-specific application settings.
- Determination of user permissions.
- Preparation of the application interface.

Initialization should identify missing prerequisites before they result in operational failures.

Where practical, dependencies specific to individual operations should not unnecessarily prevent unrelated functionality from being used.

Refer to [Requirements](Requirements) and [Usage](Usage) for additional information.

## Menu architecture

The application provides a dynamically generated menu based on dedicated menu functions and structured metadata.

Menu functions serve as entry points for user-initiated operational workflows.

### Menu metadata

Menu functions contain structured docstrings that are interpreted at runtime.

The metadata defines the following characteristics:

| Property | Responsibility |
|---|---|
| Menu title | Describes the operation presented to the user. |
| `space` | Controls visual separation between menu entries. |
| `ending` | Determines whether the main menu execution loop terminates after the operation. |
| `hidden` | Determines whether the operation is displayed in the main menu. |
| `permission` | Defines the authorization group required to execute the operation. |

This approach allows menu presentation and operation-specific metadata to be maintained together with the corresponding function.

The metadata format is part of the application's runtime behavior and must not be modified without considering its dependencies.

Refer to [Development guidelines](Development-guidelines) for the required docstring structure.

### Execution methods

Operational workflows can be initiated through:

- Interactive selection from the main menu.
- Direct execution using a menu option number supplied as a script argument.

Both execution methods must be subject to the applicable authorization requirements.

Menu visibility must not be considered a substitute for authorization.

## SecureCRT terminal communication

Reliable terminal communication is a fundamental requirement for automated network device management.

Unlike structured API communication, CLI-based automation depends on the interpretation of terminal output, device prompts, command execution and synchronization.

SecureCRT terminal communication therefore requires careful handling of:

- Command transmission.
- Command execution timing.
- Terminal input and output buffers.
- Device prompts.
- Expected response strings.
- Synchronization between the application and the connected device.

### Communication mechanisms

The application uses combinations of SecureCRT scripting methods to establish predictable terminal behavior.

| Method | Primary purpose |
|---|---|
| `Send()` | Transmit commands or other input to the connected device. |
| `WaitForString()` | Wait for an expected string in the terminal output. |
| `ReadString()` | Retrieve terminal output until a specified terminating string is encountered or the operation times out. |
| `Sleep()` | Introduce a controlled delay before continuing execution. |

These mechanisms are combined according to the requirements of individual operational workflows.

### Timing and synchronization

Terminal communication implementations have been developed and refined through operational experience over several years.

They accommodate differences between:

- Network device models.
- Network operating systems and software versions.
- Serial console and SSH connections.
- Command execution and response times.
- Terminal buffer behavior.
- Device-specific command output.
- Hardware performance.

A device may acknowledge input or display a command prompt before all relevant internal processing has been completed.

Similarly, terminal output may not become available at the same rate across different devices and connection types.

Timing and synchronization mechanisms must therefore be evaluated in the context of actual device behavior.

### Modification of established communication mechanisms

Seemingly redundant wait operations, synchronization mechanisms or delays may exist for reasons that are not immediately apparent from the source code.

Removing or modifying these mechanisms may result in:

- Lost characters.
- Incomplete command output.
- Incorrect interpretation of device responses.
- Synchronization issues.
- Commands being transmitted prematurely.
- Unexpected device behavior.
- Incomplete or incorrect device configuration.

> [!WARNING]
> Established terminal communication mechanisms must not be modified solely on the basis of static analysis findings, stylistic preferences or assumptions about device response behavior.
>
> Changes must be validated through practical functional testing against representative network devices and connection types.

Where the reason for a timing or synchronization mechanism is not apparent, the underlying technical or operational consideration should be documented close to the implementation.

## Device abstraction

The application is designed to provide standardized operational functionality across supported network device models.

Hardware-specific and model-specific differences are maintained through centralized device model definitions and handled by the relevant application functions.

This approach reduces the need to duplicate complete operational workflows for individual device models.

Model-specific behavior should, where practical, be implemented through:

- Centralized model definitions.
- Reusable functions.
- Explicit capability checks.
- Controlled conditional behavior.

Device-specific exceptions should be documented when their purpose cannot easily be derived from the implementation.

Refer to [Configuration files](Configuration-files) and [Supported devices](Supported-devices).

## Configuration architecture

Application configuration is maintained separately from the Python source code.

The configuration architecture distinguishes between:

- User-specific settings.
- Application-wide settings.
- Environment-specific configuration.
- Device model definitions.
- Network definitions.
- Infrastructure system-specific definitions.

This separation supports portability, maintainability and adaptation to changes in the operational environment.

Kungsbacka-specific configuration should not be embedded directly in the Python source code when it can be maintained externally.

Refer to [Configuration files](Configuration-files) for detailed information.

## Integration architecture

Communication with supporting infrastructure systems is logically separated from the operational workflows that use them.

Integration-specific functions should encapsulate the technical details associated with:

- Authentication.
- API communication.
- Request construction.
- Response processing.
- Error handling.
- System-specific behavior.

Operational workflows should reuse these functions rather than implement system-specific communication independently.

This approach limits the impact of changes to individual infrastructure systems and reduces duplicated implementation.

Refer to [Integrations](Integrations).

### Cross-system operations

Some operational workflows perform changes across multiple independent infrastructure systems.

These systems do not necessarily provide a shared transactional mechanism.

Consequently, a failure in one system may occur after changes have already been applied to other systems.

The architecture must consider:

- Partial execution.
- Uncertain operation outcomes.
- Dependencies between operational steps.
- Verification of completed changes.
- Safe repetition of operations.
- Recovery and remaining manual actions.

Automatic rollback must not be assumed to be possible or appropriate.

## Credential architecture

Credential management is centralized through Passbolt.

The application separates credential retrieval from the operational functionality that requires authentication information.

The architecture supports:

- Retrieval of personal and shared credential resources.
- Separation of standard and privileged accounts.
- Cryptographic authentication.
- Multi-factor authentication where required.
- Offline credential access.

Sensitive information must be protected throughout its processing, storage and transmission.

Credentials should only be retained for as long as required by their intended purpose.

Offline credential handling must balance operational continuity against information security requirements.

Refer to [Credential management](Credential-management) and [Information security](Information-security).

## Architectural priorities

Development and maintenance activities prioritize the following characteristics, in descending order:

1. Operational reliability.
2. Predictable device behavior.
3. Compatibility with supported network equipment.
4. Maintainability and readability.
5. Ease of distribution and execution.
6. Compliance with Python coding conventions where technically appropriate.

Security is a fundamental requirement across all priorities.

Architectural decisions must consider the practical consequences of changes within the intended operational environment.

Conventional development practices should be followed where appropriate, but must not be applied mechanically when doing so would compromise established operational functionality.

## Architectural decision management

Significant architectural decisions should be documented to preserve technical knowledge and support long-term maintainability.

Documentation should explain:

- The technical or operational problem.
- The selected architectural approach.
- The rationale behind the decision.
- Relevant constraints and dependencies.
- Known trade-offs.
- Conditions under which the decision should be reconsidered.

Established architectural decisions may be reconsidered when the underlying technical constraints or operational requirements change.

Alternative implementations must be evaluated against the application's architectural priorities and validated through representative functional testing.

Refer to [Development guidelines](Development-guidelines) and [Testing and validation](Testing-and-validation).

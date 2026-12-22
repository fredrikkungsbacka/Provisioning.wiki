# Cisco Provisioning Script

## Overview

The Cisco Provisioning Script provides an interactive and standardized framework for deploying, configuring, managing and maintaining network infrastructure.

Developed and maintained by the Network Team at Digitalt center, Kungsbacka Municipality, the application supports the operational management of the municipality's network infrastructure.

Originally developed to automate the provisioning of new and existing network switches, the script has evolved into a consolidated operational tool covering a broader range of network management tasks.

The application combines device communication, infrastructure system integrations, centralized credential management and standardized configuration within a single interface.

## Objectives

The primary objectives of the application are to:

- Automate recurring installation, configuration and maintenance tasks.
- Ensure consistent configuration across supported network devices.
- Reduce manual intervention and the risk of human error.
- Minimize dependencies on individual knowledge and experience.
- Consolidate frequently used operational functionality into a single interface.
- Simplify interactions with supporting infrastructure systems.
- Automatically accommodate model-specific differences and known compatibility limitations.
- Support knowledge transfer and long-term maintainability.
- Improve operational reliability and continuity.

The application is designed to handle common operational scenarios and known edge cases while maintaining predictable device behavior.

## Functional scope

The application provides functionality within the following operational areas:

| Area | Description |
|---|---|
| Device provisioning | Automated installation and standardized configuration of supported network devices. |
| Device management | Registration, removal, renaming and software upgrades of network devices. |
| Interface configuration | Standardized configuration of access and trunk interfaces. |
| VLAN management | Centralized VLAN definitions and standardized device configuration. |
| Endpoint management | Creation, modification and retrieval of endpoints in Cisco ISE. |
| Operational diagnostics | Retrieval of device, interface and endpoint information. |
| Session management | Establishment and management of serial console and SSH sessions. |
| Bulk operations | Execution of standardized command sequences across multiple devices. |
| Certificate management | Generation and processing of certificates and cryptographic material. |
| Developer utilities | Supporting functionality for application development and maintenance. |

Refer to [Menu options](Menu-options) for detailed descriptions of individual operations.

## System integrations

The application integrates with supporting infrastructure systems through their respective APIs and communication mechanisms.

These integrations enable automated configuration, registration, information retrieval and validation across multiple independent systems.

Centralized credential management is provided through Passbolt, including support for offline credential access when connectivity to Passbolt is unavailable.

Application configuration and environment-specific data are maintained separately from the Python source code.

Refer to [Integrations](Integrations) and [Configuration files](Configuration-files) for additional information.

## Design principles

The development and maintenance of the application are governed by the following principles.

### Operational reliability

Operational correctness and predictable device behavior take precedence over stylistic preferences and unnecessary technical complexity.

### Standardization

Recurring operational tasks should be performed consistently across supported devices and infrastructure systems.

### Security

Sensitive information must be protected throughout its processing, storage and transmission.

Security must be considered throughout the application's design, development, maintenance and operational use.

### Portability

Selected application components should be suitable for distribution outside the municipality through platforms such as GitHub, subject to applicable authorization and information security requirements.

### Configuration separation

Kungsbacka-specific settings and configuration data must not be embedded in the Python source code when they can be maintained separately.

### Platform compatibility

Windows is the primary supported operating system.

Future support for additional operating systems should be considered when designing new functionality, where technically appropriate.

### Code quality

Established Python coding practices should be followed where technically appropriate.

Intentional deviations must be justified by platform limitations, compatibility requirements or operational experience.

### Readability

Source code and documentation should be clear, descriptive and accessible to other developers and maintainers.

### Encapsulation

The use of global variables and shared mutable state should be minimized.

### Reusability

Functions should be self-contained and reusable whenever practical.

### Simplicity

Unnecessary complexity and obscure programming techniques should be avoided.

### Compatibility

Changes to existing functionality must consider dependencies, configuration compatibility and established operational workflows.

### Maintainability

The application should be structured and documented to support long-term maintenance, knowledge transfer and continued development.

### Operational continuity

Dependencies on individual personnel, infrastructure systems and external services should be minimized where technically appropriate and consistent with security requirements.

## Documentation

### Getting started

| Page | Description |
|---|---|
| [Requirements](Requirements) | Technical and operational prerequisites. |
| [Installation](Installation) | Workstation preparation and application installation. |
| [Usage](Usage) | Application execution and general operational guidance. |
| [Menu options](Menu-options) | Detailed descriptions of available operations. |

### Technical documentation

| Page | Description |
|---|---|
| [Architecture](Architecture) | Architectural design, technical decisions and platform-specific constraints. |
| [Integrations](Integrations) | Infrastructure system integrations and operational dependencies. |
| [Configuration files](Configuration-files) | Configuration structure, purpose and maintenance. |
| [Credential management](Credential-management) | Authentication, credential retrieval and offline access. |
| [Supported devices](Supported-devices) | Supported network devices and model-specific considerations. |

### Development and maintenance

| Page | Description |
|---|---|
| [Development guidelines](Development-guidelines) | Coding practices, documentation conventions and error handling. |
| [Testing and validation](Testing-and-validation) | Functional testing and quality assurance. |
| [Release management](Release-management) | Application versioning, distribution and change management. |
| [References](References) | Technical documentation, API references and development resources. |

### Operations and governance

| Page | Description |
|---|---|
| [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) | Troubleshooting guidance and established technical limitations. |
| [Backup and recovery](Backup-and-recovery) | Backup requirements and application recovery procedures. |
| [Information security](Information-security) | Security principles and handling of sensitive information. |
| [Copyright and terms of use](Copyright-and-terms-of-use) | Intellectual property, authorized use and distribution restrictions. |

## Documentation principles

Documentation is considered an integral part of the application and must be maintained alongside the source code.

The documentation should:

- Describe actual application behavior.
- Provide clear and actionable operational guidance.
- Explain significant technical decisions and intentional deviations.
- Document known limitations and established workarounds.
- Support independent installation, operation, troubleshooting and maintenance.
- Avoid unnecessary duplication of information.
- Remain independent of specific software versions unless version-specific requirements are relevant.

Changes affecting application functionality, configuration, dependencies or operational behavior should be reflected in the relevant documentation.

## Ownership and maintenance

The Cisco Provisioning Script is developed and maintained by the Network Team at Digitalt center, Kungsbacka Municipality.

The application and its documentation are maintained to support standardized network operations, operational reliability and long-term knowledge transfer.

Use and distribution of the application are subject to the conditions described in [Copyright and terms of use](Copyright-and-terms-of-use).

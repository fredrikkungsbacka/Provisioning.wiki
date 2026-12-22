# Cisco Provisioning Script

## Overview

The Cisco Provisioning Script provides an interactive and standardized framework for deploying, configuring, managing and maintaining network infrastructure.

Developed and maintained by the Network Team at Digitalt center, Kungsbacka Municipality, the application has evolved from a switch provisioning script into a consolidated network management tool.

The application combines device communication, infrastructure system integrations, centralized credential management and standardized configuration within the SecureCRT execution environment.

## Objectives

The primary objectives of the application are to:

- Automate recurring operational tasks.
- Ensure consistent network device configuration.
- Reduce manual intervention and human error.
- Reduce dependencies on individual knowledge and experience.
- Consolidate frequently used operational functionality.
- Simplify interactions with supporting infrastructure systems.
- Accommodate model-specific differences and known compatibility limitations.
- Improve operational reliability, continuity and maintainability.

## Functional scope

| Area | Description |
|---|---|
| Device provisioning | Automated installation and standardized configuration of network devices. |
| Device management | Registration, removal, renaming and software upgrades. |
| Interface configuration | Standardized configuration of access and trunk interfaces. |
| VLAN management | Centralized VLAN definitions and configuration. |
| Endpoint management | Creation, modification and retrieval of endpoints in Cisco ISE. |
| Operational diagnostics | Retrieval of device, interface and endpoint information. |
| Session management | Establishment and management of serial console and SSH sessions. |
| Bulk operations | Execution of command sequences across multiple devices. |
| Certificate management | Generation and processing of certificates and cryptographic material. |
| Developer utilities | Functionality supporting application development and maintenance. |

Refer to [Menu options](Menu-options) for detailed descriptions of individual operations.

## Design principles

The following principles guide the design, development and maintenance of the application.

| Principle | Description |
|---|---|
| Operational reliability | Operational correctness and predictable device behavior take precedence over stylistic preferences. |
| Standardization | Recurring operational tasks should be performed consistently across supported devices and systems. |
| Security | Information security must be considered throughout the application lifecycle. |
| Portability | Selected components should be suitable for authorized external distribution. |
| Configuration separation | Environment-specific configuration should be maintained separately from application logic. |
| Platform compatibility | Windows is the primary supported platform. Future compatibility with other operating systems should be considered where practical. |
| Code quality | Established Python coding practices should be followed unless justified technical constraints require deviations. |
| Readability | Source code and documentation should be understandable to other developers and maintainers. |
| Encapsulation | Unnecessary dependencies on global variables and shared mutable state should be minimized. |
| Reusability | Functions should be self-contained and reusable whenever practical. |
| Simplicity | Unnecessary complexity and obscure programming techniques should be avoided. |
| Compatibility | Changes must consider existing functionality, dependencies and operational workflows. |
| Maintainability | The application should support long-term maintenance, knowledge transfer and continued development. |
| Operational continuity | Unnecessary dependencies on individual personnel, systems and services should be minimized. |

Refer to [Architecture](Architecture), [Development guidelines](Development-guidelines) and [Information security](Information-security) for further information.

## Documentation

### Getting started

| Page | Description |
|---|---|
| [Requirements](Requirements) | Technical and operational prerequisites. |
| [Installation](Installation) | Workstation preparation and application installation. |
| [Usage](Usage) | Application execution and operational guidance. |
| [Menu options](Menu-options) | Available operations and their behavior. |

### Technical documentation

| Page | Description |
|---|---|
| [Architecture](Architecture) | Architectural decisions, technical design and platform constraints. |
| [Integrations](Integrations) | Infrastructure system integrations and dependencies. |
| [Configuration files](Configuration-files) | Configuration files, their purpose and maintenance. |
| [Credential management](Credential-management) | Authentication, credential retrieval and offline access. |
| [Supported devices](Supported-devices) | Device compatibility and model-specific considerations. |

### Development and maintenance

| Page | Description |
|---|---|
| [Development guidelines](Development-guidelines) | Coding practices and source code conventions. |
| [Testing and validation](Testing-and-validation) | Testing methodology and functional validation. |
| [Release management](Release-management) | Versioning, distribution and release procedures. |
| [Changelog](https://github.com/fredrikkungsbacka/Provisioning/blob/main/CHANGELOG.md) | Historical application changes. |
| [References](References) | Technical documentation and development resources. |

### Operations and governance

| Page | Description |
|---|---|
| [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) | Troubleshooting guidance and technical limitations. |
| [Backup and recovery](Backup-and-recovery) | Backup and recovery procedures. |
| [Information security](Information-security) | Security architecture, requirements and risks. |
| [Copyright and terms of use](Copyright-and-terms-of-use) | Intellectual property, authorized use and distribution restrictions. |

## Documentation principles

Documentation is an integral part of the application and should be maintained alongside the source code.

Its primary purpose is to support independent installation, operation, troubleshooting, development and maintenance.

Documentation should:

- Accurately describe implemented application behavior.
- Provide clear and actionable instructions.
- Explain significant technical decisions and intentional deviations.
- Preserve knowledge of established workarounds and technical limitations.
- Distinguish implemented functionality from requirements and recommendations.
- Avoid unnecessary duplication.
- Remain independent of specific software versions unless version-specific information is necessary.
- Prioritize application-specific knowledge over general technical explanations.

### Single source of truth

Each information area should have a clearly defined authoritative source.

Information maintained in an authoritative source should not be unnecessarily duplicated elsewhere. Other documentation pages should provide concise summaries and references where appropriate.

Limited duplication is acceptable when necessary for installation instructions, operational procedures or security warnings.

### Authoritative sources

| Information area | Authoritative source |
|---|---|
| Application behavior | `provisioning.py` |
| Application design principles | [Home](Home) |
| Technical prerequisites | [Requirements](Requirements) |
| Installation procedures | [Installation](Installation) |
| Application usage | [Usage](Usage) |
| Available operations | [Menu options](Menu-options) |
| Architectural decisions | [Architecture](Architecture) |
| System integrations | [Integrations](Integrations) |
| Configuration documentation | [Configuration files](Configuration-files) |
| Authentication and credential handling | [Credential management](Credential-management) |
| Device model definitions | `models.json` |
| Network definitions | `networks.json` |
| VLAN definitions | `vlans.json` |
| Cisco ISE group definitions | `groups.json` |
| Application settings and managed Python dependencies | `settings.json` |
| User-specific settings | `personalsettings.json` |
| Device compatibility considerations | [Supported devices](Supported-devices) |
| Development conventions | [Development guidelines](Development-guidelines) |
| Pylint configuration | `.pylintrc` |
| Testing methodology | [Testing and validation](Testing-and-validation) |
| Release procedures | [Release management](Release-management) |
| Historical application changes | `CHANGELOG.md` |
| Troubleshooting | [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) |
| Backup and recovery procedures | [Backup and recovery](Backup-and-recovery) |
| Application-specific security requirements and risks | [Information security](Information-security) |
| Terms of use and distribution | [Copyright and terms of use](Copyright-and-terms-of-use) |
| Technical references | [References](References) |

If documentation describing implemented behavior conflicts with the source code or active configuration, the discrepancy must be investigated and corrected.

The source code describes actual implementation but does not override applicable security requirements or organizational policies.

### Documentation terminology

The following terminology is used to distinguish different types of information.

| Terminology | Meaning |
|---|---|
| The application ... | Implemented application behavior. |
| Must | Mandatory requirement. |
| Should | Recommended practice. |
| May | Permitted or optional behavior. |
| Currently | Existing condition or limitation. |
| Planned | Functionality or improvements not yet implemented. |

Requirements and recommendations must not be presented as implemented functionality unless their implementation has been verified.

### Writing conventions

Documentation should follow these conventions:

- Use American English.
- Use sentence case for headings.
- Use official product and technology names.
- Use inline code formatting for filenames, paths, commands and configuration properties.
- Use code blocks for command sequences and source code examples.
- Use relative links between Wiki pages.
- Preserve original names of local directories and localized application interface elements where necessary.
- Use warnings and important notices where operational or security consequences require particular attention.

### Documentation maintenance

Changes affecting application functionality, configuration, dependencies, security or operational behavior should be reflected in the relevant documentation.

When updating documentation:

1. Identify the authoritative source.
2. Update the relevant information.
3. Review affected references and dependent documentation.
4. Remove obsolete or conflicting information.
5. Verify consistency with the application and its operational environment.

Historical application changes should be maintained in the changelog rather than duplicated throughout the Wiki.

## Ownership and maintenance

The Cisco Provisioning Script and its documentation are developed and maintained by the Network Team at Digitalt center, Kungsbacka Municipality.

Applicable organizational policies and information security requirements take precedence over application-specific documentation.

Use and distribution of the application are subject to [Copyright and terms of use](Copyright-and-terms-of-use).

[GitHub repository](https://github.com/fredrikkungsbacka/Provisioning)
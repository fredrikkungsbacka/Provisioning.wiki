# Information security

## Overview

The Cisco Provisioning Script performs administrative operations against network devices and supporting infrastructure systems.

The application processes authentication credentials, infrastructure configuration, operational information and cryptographic material.

Information security is therefore a fundamental requirement throughout application development, distribution, execution and maintenance.

This document describes application-specific security principles, technical design decisions and associated security considerations.

Applicable organizational information security requirements remain authoritative.

## Security objectives

| Objective | Application-specific consideration |
|---|---|
| Confidentiality | Protect credentials, private keys and sensitive infrastructure information. |
| Integrity | Prevent unauthorized modification of application code, configuration and operational data. |
| Availability | Maintain operational functionality and appropriate recovery capabilities. |
| Authenticity | Verify identities, infrastructure services and applicable cryptographic information. |
| Accountability | Support identification and investigation of administrative activities. |

Security requirements must be considered alongside operational reliability, compatibility and maintainability.

## Trust boundaries

The application operates across several independent environments and trust boundaries.

| Environment | Security consideration |
|---|---|
| Windows workstation | Local execution environment and protection of user-specific data. |
| SecureCRT | Administrative sessions, terminal communication and session configuration. |
| Python application | Execution of operational workflows and processing of sensitive information. |
| Passbolt | Centralized credential storage and access control. |
| Network devices | Device authentication, authorization and configuration integrity. |
| Infrastructure systems | API authentication, authorization and data integrity. |
| Shared document library | Integrity and controlled distribution of operational files. |
| GitHub | Source code version control and documentation. |
| Python package repositories | Software dependency integrity and supply chain security. |

Successful authentication within one environment does not automatically establish authorization within another.

Each infrastructure system must independently enforce its applicable security requirements.

## Authentication and authorization

Administrative access must be based on authorized identities and appropriate permissions.

The application must not be considered a replacement for authentication and authorization mechanisms implemented by target infrastructure systems.

### Application authorization

The application determines available and permitted menu operations based on user permissions and operation-specific authorization requirements.

Authorization applies to both interactive menu execution and direct execution through script arguments.

Hidden menu options must not be considered an independent authorization mechanism.

Because the application is executed locally from Python source code, application-level authorization must not be treated as an independent security boundary against a user capable of modifying the source code.

Target system authorization and credential access controls remain essential.

### Privileged access

Standard and privileged identities are maintained separately.

Privileged credentials should only be used for operations requiring elevated permissions.

Administrative accounts should be individually attributable wherever supported by the target infrastructure system.

Permissions should be limited to those required for the intended operational responsibilities.

Refer to [Credential management](Credential-management) for the application's personal credential resources.

## Credential protection

Passbolt provides centralized management of authentication credentials used by the application.

Credential retrieval is logically separated from the operational workflows requiring authentication information.

The application supports cryptographic authentication, multi-factor authentication, personal and shared credential retrieval and runtime credential caching.

### Credential handling

| Credential material | Protection consideration |
|---|---|
| Passbolt private key | Protect against unauthorized access, modification and disclosure. |
| Private key passphrase | Must not be exposed through logs, configuration files or diagnostic output. |
| Personal credentials | Maintain appropriate individual access and current authentication information. |
| Shared credentials | Restrict access to authorized users and operational requirements. |
| Authentication tokens | Protect against disclosure and unauthorized reuse. |
| Runtime credential cache | Limit retention to the intended application execution. |
| Offline credential exports | Apply particularly restrictive storage and handling requirements. |

Credentials must not be embedded in source code or ordinary application configuration files.

### Runtime credential caching

Retrieved credentials may be retained in application memory during execution to support subsequent operational workflows.

Runtime caching reduces repeated authentication requirements but also increases the period during which decrypted credentials may be available within the application process.

Changes to credentials or resource permissions may not immediately affect credentials already retrieved by a running application instance.

Restarting the application may be necessary to retrieve updated authentication information.

Python runtime behavior does not independently guarantee immediate or secure erasure of sensitive information from process memory.

Refer to [Credential management](Credential-management) for credential retrieval, validation and cache behavior.

## Communication security

Communication with infrastructure systems must use appropriate authentication and transport protection.

Certificate validation and service identity verification must not be disabled merely to resolve connectivity or compatibility issues.

### HTTPS and TLS

HTTPS-based integrations should verify the identity of the intended infrastructure service using trusted certificate authorities.

The Passbolt integration requires TLS certificate verification.

Certificate trust files and applicable trust configuration must be protected against unauthorized modification.

Certificate validation failures should be investigated and resolved rather than bypassed.

### SSH

SSH provides protected communication with network devices.

The operational SecureCRT configuration intentionally enables automatic acceptance of previously unknown SSH host keys.

This simplifies initial connections to newly provisioned network devices but reduces protection against impersonation during first-time connections.

This behavior must not be interpreted as independent verification of the connected device's identity.

Appropriate compensating measures should include:

- Verification of the intended target device.
- Use of controlled administrative network paths.
- Investigation of unexpected SSH host key changes.
- Independent host key verification where operationally appropriate.

Automatic acceptance of previously unknown host keys does not establish that changed host keys should be accepted without investigation.

Refer to [Installation](Installation).

### Serial console

Serial console communication depends primarily on physical access to the intended network device.

Before initiating administrative operations, the operator must verify that the console connection corresponds to the intended device.

Physical console access must be appropriately controlled.

## Cryptographic material

The application uses cryptographic functionality for credential management and certificate-related operations.

### OpenPGP and GnuPG

The Passbolt integration uses OpenPGP and GnuPG for authentication, decryption and cryptographic verification.

Temporary cryptographic resources must be handled securely.

Cryptographic verification failures must not be bypassed to allow credential processing to continue.

Refer to [Credential management](Credential-management) for implementation details.

### Certificate management

Certificate-related operations may generate or process:

- Certificate signing requests.
- Private keys.
- Certificates.
- Certificate chains.
- PFX files.

Private keys and certificate packages containing private keys require appropriate protection throughout generation, storage, transfer and subsequent use.

Generated cryptographic material must not be included in general application distributions, ordinary source code repositories or unrestricted diagnostic information.

Temporary and obsolete cryptographic material should be handled according to applicable organizational requirements.

## Offline credential access

Offline credential access provides limited operational continuity when normal Passbolt connectivity is unavailable.

The offline credential workflow uses a locally available export containing decrypted shared credential information.

Offline exports contain sensitive authentication information in plaintext.

> [!WARNING]
> Offline credential exports must be treated as highly sensitive information. Unauthorized access may expose credentials for multiple infrastructure systems or network devices.

### Security limitations

Offline credential access introduces limitations compared with normal online credential retrieval.

| Limitation | Consequence |
|---|---|
| Plaintext credential storage | File access may directly expose authentication secrets. |
| Credential freshness | Exported credentials may no longer correspond to current target system credentials. |
| Resource permissions | Changes to Passbolt resource permissions do not revoke existing offline copies. |
| Authenticity | Structural validation does not independently establish cryptographic authenticity. |
| Integrity | Modified exports may remain structurally valid. |
| Distribution | Exported files may contain a broader collection of shared credentials than required for an individual operation. |

Offline credential files must originate from a trusted source and be protected against unauthorized access and modification.

Offline credential access must not be used to circumvent normal authentication failures or authorization requirements.

Refer to [Credential management](Credential-management) for activation conditions, export behavior and validation limitations.

## Application and configuration integrity

The application source code and supporting configuration files directly influence administrative operations.

Unauthorized modification may result in incorrect configuration, credential exposure or unauthorized infrastructure changes.

### Source code protection

Operational source code should originate from the established application distribution location.

Access to modify shared operational source code must be appropriately controlled.

Development revisions must not unintentionally replace validated operational revisions.

Significant changes should remain traceable through version control and the established release process.

### Configuration protection

Shared configuration files may contain sensitive infrastructure information and operational parameters.

Unauthorized modification of configuration files may affect:

- Infrastructure service connections.
- Certificate trust.
- Device model selection.
- Target firmware.
- Network configuration.
- VLAN configuration.
- Python dependency installation.

Configuration files must receive appropriate access protection and compatibility validation.

Refer to [Configuration files](Configuration-files).

### Distribution integrity

The operational application and shared configuration files are distributed through the established shared document library and accessed through OneDrive synchronization.

Distribution must preserve the integrity and compatibility of the intended application files.

Synchronization alone does not provide independent cryptographic verification of application integrity.

Access permissions, version history and established release procedures should be used to reduce the risk of unauthorized or unintended modifications.

Refer to [Release management](Release-management).

## Software supply chain security

The application depends on SecureCRT, Python, GnuPG and third-party Python packages.

Changes to these components may affect application security independently of changes to the application source code.

### Python dependencies

The application automatically verifies, installs and maintains required Python packages.

Managed package definitions are maintained centrally in `settings.json`.

Automatic dependency maintenance supports operational compatibility and access to software updates but introduces software supply chain risks.

Relevant risks include:

- Compromised packages or package repositories.
- Malicious or incorrectly identified dependencies.
- Vulnerabilities in direct and transitive dependencies.
- Unexpected package behavior following updates.
- Unauthorized modification of centralized package definitions.

Package definitions should be reviewed before introducing new dependencies.

Packages should originate from approved and trusted sources.

Certificate verification must remain enabled during package retrieval.

Dependency versions and security findings should be evaluated when investigating compatibility or security issues.

Refer to [Release management](Release-management).

### Supporting software

Installation resources for SecureCRT, Python, GnuPG and device drivers should originate from trusted sources.

Installation resources maintained in shared distribution locations must be protected against unauthorized modification.

Refer to [Installation](Installation).

## Operational security

The application performs operations that may modify network devices, authentication systems and supporting infrastructure.

Incorrect execution may affect individual devices, multiple network segments or dependent services.

### Configuration-changing operations

Before initiating an operation that modifies infrastructure:

- Verify the intended target.
- Verify required permissions.
- Review the intended configuration changes.
- Consider the potential operational impact.
- Ensure appropriate recovery capabilities.
- Fulfill applicable change management requirements.

Operations must not be repeated blindly following unsuccessful or uncertain execution.

### Destructive and bulk operations

Factory default, device removal, firmware management and bulk configuration require particular consideration.

Bulk operations may significantly increase the operational impact of incorrect commands or target selection.

Target lists and command files must be reviewed before execution.

Applicable confirmation dialogs support operational safety but do not replace operator responsibility.

### Partial execution

Operations involving multiple independent infrastructure systems may complete only partially.

An unsuccessful application result does not necessarily mean that no changes have been applied.

The actual state of affected systems must be established before repeating an operation or initiating recovery.

Refer to [Usage](Usage), [Testing and validation](Testing-and-validation) and [Backup and recovery](Backup-and-recovery).

## Logging and accountability

Application output, SecureCRT session logs and infrastructure system audit records support troubleshooting and investigation of administrative activities.

Application logging does not replace independent audit logging within target infrastructure systems.

Available audit information should support identification of:

- Administrative identities.
- Affected devices or infrastructure objects.
- Relevant operations.
- Operation results.
- Unsuccessful authentication attempts.
- Significant configuration changes.

Actual audit capabilities depend on the application operation and the affected infrastructure system.

### Sensitive diagnostic information

Logs and diagnostic output may contain sensitive infrastructure information.

Passwords, authentication tokens, private keys and decrypted credential information must not be unnecessarily exposed through logging or error handling.

Diagnostic information must be reviewed and sanitized before being shared outside authorized environments.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

## Information handling

Information processed or generated by the application must be handled according to applicable organizational information security requirements.

| Information category | Handling consideration |
|---|---|
| Source code | Protect integrity and review external publication. |
| Configuration files | Protect sensitive infrastructure information and operational integrity. |
| Network information | Restrict disclosure according to applicable information classification. |
| Authentication credentials | Restrict access to authorized users and intended purposes. |
| Private keys | Apply appropriate cryptographic material protection. |
| Offline credential exports | Apply restrictive access, storage and retention controls. |
| Logs and diagnostic output | Review and sanitize before external distribution. |
| Backup files | Apply protection appropriate to their contents. |

The absence of authentication credentials does not independently establish that information is suitable for public disclosure.

## External publication

Source code, documentation and supporting information must be reviewed before publication in externally accessible repositories.

Particular attention should be given to:

- Authentication credentials.
- Private keys and authentication tokens.
- Internal infrastructure identifiers.
- Network addressing and topology information.
- Environment-specific configuration.
- Sensitive operational procedures.
- Diagnostic information.
- Historical Git commits and repository contents.

Removing sensitive information from the current source code revision does not necessarily remove it from Git history, existing clones or previously distributed copies.

External publication must comply with applicable organizational requirements and authorization.

Refer to [Copyright and terms of use](Copyright-and-terms-of-use).

## Security-related design decisions

The application contains technical design decisions that balance security, operational requirements and platform constraints.

| Design decision | Operational benefit | Security consideration |
|---|---|---|
| Automatic acceptance of unknown SSH host keys | Simplified initial device connectivity. | Reduced first-connection identity verification. |
| Runtime credential caching | Reduced repeated authentication. | Decrypted credentials remain available during execution. |
| Offline credential exports | Operational continuity during Passbolt unavailability. | Plaintext credential storage and limited authenticity verification. |
| Automatic Python dependency maintenance | Simplified dependency administration. | Software supply chain and compatibility risks. |
| Locally executed Python source code | Maintainability and straightforward distribution. | Local modification can bypass application-level controls. |
| Centralized file distribution | Consistent access to operational files. | Distribution integrity depends on appropriate access controls. |
| CLI-based automation | Compatibility with network device administration. | Unexpected device responses may affect operational integrity. |

These decisions must be understood and evaluated when modifying the application or its operational environment.

Documenting a technical design decision does not constitute formal acceptance of its associated risks.

Where required, risk acceptance must be handled through the applicable organizational process.

## Secure development

Security considerations must be incorporated into application development and maintenance.

Development activities should consider:

- Input and response validation.
- Authentication and authorization.
- Secure communication.
- Dependency security.
- Protection of sensitive information.
- Predictable error handling.
- Operational integrity.
- Appropriate resource cleanup.

Pylint, Mypy and Bandit support identification of programming errors, type inconsistencies and common security weaknesses.

Static analysis does not independently establish that the application is secure.

Refer to [Development guidelines](Development-guidelines) and [Testing and validation](Testing-and-validation).

## Security incidents

Suspected unauthorized access, credential disclosure, source code modification or other security incidents must be handled according to applicable organizational incident management procedures.

Depending on the incident, appropriate actions may include:

1. Restrict affected application functionality or access.
2. Preserve relevant diagnostic information and evidence.
3. Identify affected credentials, files and infrastructure systems.
4. Revoke or rotate potentially exposed credentials.
5. Investigate unauthorized configuration or source code changes.
6. Restore trusted application and configuration versions.
7. Verify the operational environment before resuming normal use.

Credential rotation must consider existing offline exports and previously retrieved credentials.

Restoring a previous application version does not independently resolve credential exposure or unauthorized infrastructure changes.

Refer to [Backup and recovery](Backup-and-recovery).

## Security review

Application security should be reviewed when significant changes affect:

- Authentication or authorization mechanisms.
- Passbolt integration.
- Cryptographic functionality.
- Certificate trust configuration.
- External infrastructure integrations.
- Dependency management.
- Application distribution.
- Offline credential functionality.
- Administrative or destructive operations.

Identified risks, limitations and required corrective actions should be documented and addressed through applicable development and organizational processes.

Security-related application changes should be recorded in the `Security` category of the [Changelog](https://github.com/fredrikkungsbacka/Provisioning/blob/main/CHANGELOG.md) where applicable.

## Related documentation

- [Architecture](Architecture)
- [Credential management](Credential-management)
- [Configuration files](Configuration-files)
- [Installation](Installation)
- [Development guidelines](Development-guidelines)
- [Testing and validation](Testing-and-validation)
- [Release management](Release-management)
- [Backup and recovery](Backup-and-recovery)
- [Copyright and terms of use](Copyright-and-terms-of-use)
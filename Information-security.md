# Information security

## Overview

The Cisco Provisioning Script provides administrative access to network devices and supporting infrastructure systems.

Due to its ability to retrieve sensitive information, access privileged credentials and modify infrastructure configuration, the application must be treated as a security-critical administrative tool.

This document describes the application-specific security architecture, security requirements, known risks and intentional security trade-offs.

Applicable organizational information security policies and requirements take precedence over this documentation.

## Security objectives

| Objective | Application-specific purpose |
|---|---|
| Confidentiality | Protect credentials, cryptographic material and sensitive infrastructure information. |
| Integrity | Protect application code, configuration files and infrastructure against unauthorized or unintended modification. |
| Availability | Maintain operational functionality and appropriate recovery capabilities. |
| Accountability | Support individual accountability and traceability of administrative activities. |

Security by design, least privilege, defense in depth and separation of standard and privileged accounts are fundamental design principles.

## Security architecture

The application operates across multiple independent trust boundaries.

| Trust boundary | Security responsibility |
|---|---|
| Windows workstation | User identity, endpoint protection and local execution environment. |
| SecureCRT | Administrative sessions, device communication and terminal output. |
| Application | Input validation, operation selection and menu-level authorization. |
| Passbolt | Authentication, credential protection and resource authorization. |
| Network infrastructure | Administrative connectivity and network segmentation. |
| Target systems | Authentication, authorization and administrative accountability. |
| GitHub | Source code and documentation integrity. |
| Teams and OneDrive | Integrity and controlled distribution of operational files. |
| Software repositories | Integrity and availability of third-party dependencies. |

Security controls must be maintained across these boundaries. Trust established within one system must not automatically be extended to another.

Refer to [Architecture](Architecture) for the application architecture and technical design decisions.

## Authentication and authorization

The application uses authentication and authorization mechanisms provided by its supporting systems.

Application-level authorization determines which menu operations a user may initiate based on configured permission requirements and group membership.

Authorization must be enforced regardless of whether an operation is initiated through:

- The interactive main menu.
- Direct script arguments.
- The SecureCRT Button Bar.

Hidden menu options must not be considered an access control mechanism.

### Independent authorization layers

| Authorization layer | Purpose |
|---|---|
| Application | Restrict access to application operations. |
| Passbolt | Restrict access to credential resources. |
| Network | Restrict connectivity to administrative interfaces. |
| Target devices | Restrict administrative access and command execution. |
| Infrastructure APIs | Restrict access to resources and administrative operations. |
| File storage | Restrict access to source code, configuration and sensitive files. |

Successful authorization at one layer does not establish authorization at another.

### Application-level authorization limitations

> [!IMPORTANT]
> Application-level authorization must not be treated as an independent security boundary.

The application executes within a locally accessible Python environment. Users with sufficient access to the execution environment may potentially modify or bypass application-level restrictions.

Effective authorization must therefore also be enforced through credential access controls, target system permissions, network security and workstation protection.

## Privileged access

Standard and privileged authentication information must be maintained separately.

Privileged accounts should only be used when required by the intended operation.

The application should support individual administrative identities wherever the target system permits them.

Shared administrative credentials should be limited to situations where individual authentication is unavailable or operationally unsuitable.

Access to shared privileged credentials must be restricted to authorized personnel.

The application must not be used to circumvent established privileged access controls.

Refer to [Credential management](Credential-management) for personal and shared credential configuration.

## Credential protection

Passbolt is the application's centralized credential management platform.

Passwords, private keys, authentication tokens and other secrets must not be embedded in the Python source code or ordinary shared configuration files.

### Credential exposure

Credential information may exist in different locations during application execution.

| Location | Security consideration |
|---|---|
| Passbolt | Protected through the platform's authentication, encryption and authorization mechanisms. |
| Local private key file | Requires protected user-specific storage. |
| Temporary GnuPG environment | Requires isolation and appropriate cleanup. |
| Application process memory | Contains retrieved credentials and authentication-related information during execution. |
| Offline credential exports | Contains decrypted credentials outside Passbolt's ordinary protection mechanisms. |

### Runtime credential caching

The application retains validated credentials in memory during execution.

This reduces repeated authentication but introduces a risk of continued credential exposure during an active application session.

Credential rotation or revocation in Passbolt does not necessarily invalidate credentials already retrieved by the application.

Python does not provide guaranteed secure erasure of all sensitive objects from process memory.

Users should terminate application sessions when they are no longer required.

### Credential compromise

Suspected credential exposure must be evaluated according to the affected credential type and its potential operational impact.

Revoking access to a Passbolt resource alone may not be sufficient if the underlying credentials have already been retrieved or exported.

Affected passwords, authentication tokens or cryptographic keys may require rotation or revocation.

Refer to [Credential management](Credential-management) for authentication mechanisms, cryptographic verification, credential retrieval and runtime caching behavior.

## Communication security

Administrative communication should use authenticated and encrypted protocols wherever supported.

### HTTPS and TLS

Infrastructure API communication should use HTTPS with appropriate certificate verification.

TLS certificate verification is mandatory for normal Passbolt integration.

Certificate validation failures must be investigated rather than resolved by disabling verification.

Changes to trusted certificate authorities, certificate fingerprints or other trust configuration must be evaluated before implementation.

Any integration-specific exceptions must be documented and assessed.

### SSH host key verification

The operational SecureCRT configuration intentionally enables automatic acceptance of previously unknown SSH host keys.

This facilitates automated provisioning and administrative workflows involving new or previously unknown devices.

However, automatic acceptance reduces assurance that an initial SSH connection has been established with the intended device.

The associated risk should be managed through appropriate compensating controls, such as:

- Restricted access to administrative networks.
- Network segmentation.
- Verification of target device identity.
- Validation of expected device addresses.
- Investigation of unexpected host key changes.

Automatic acceptance of previously unknown host keys must not be interpreted as authorization to accept unexpected changes to previously trusted host keys.

Refer to [Installation](Installation) for the required SecureCRT configuration.

### Serial console access

Serial console access must be treated as privileged administrative access.

Physical connectivity does not independently establish target device identity or user authorization.

The connected device must be identified before configuration-changing or destructive operations are initiated.

## Cryptographic security

Cryptographic functionality should rely on established standards and maintained software libraries.

Custom cryptographic algorithms or protocols should not be introduced where established alternatives are available.

### Passbolt cryptography

The Passbolt integration uses OpenPGP and GnuPG for cryptographic authentication and credential decryption.

Security-related mechanisms include public key fingerprint verification, signature verification and temporary keyring isolation.

Unexpected changes to trusted cryptographic identities must be investigated.

Refer to [Credential management](Credential-management) for implementation details.

### Certificate and private key management

The application provides functionality for generating certificate signing requests, private keys and certificate packages.

Generated private keys and certificate packages containing private keys must be protected against unauthorized access and disclosure.

Cryptographic algorithms, key sizes and certificate parameters must comply with applicable organizational requirements.

Private key material must not be unnecessarily duplicated or exposed through logs, source code repositories or shared application directories.

Cryptographic implementations should remain adaptable to changing security requirements, including future post-quantum cryptographic requirements.

## Application and configuration integrity

The application performs privileged operations based on its Python source code and external configuration files.

Unauthorized modification of either component may result in credential exposure, unauthorized administrative activity or infrastructure disruption.

### Source code

Source code integrity should be maintained through:

- Restricted repository modification permissions.
- Individual developer identities.
- Traceable changes.
- Review of security-sensitive changes.
- Identification of released versions.
- Availability of previously validated versions.

Signed commits, signed tags or cryptographically verified release artifacts may provide additional integrity assurance.

### Operational distribution

The operational application is distributed through the Network Team's shared document library.

Modification permissions must be restricted to authorized maintainers.

Operational users should obtain the application and its supporting files from the designated distribution location.

File synchronization alone does not establish the authenticity or integrity of distributed files.

### Configuration files

Configuration files influence device selection, infrastructure connectivity, credential retrieval, authorization and operational behavior.

Unauthorized configuration changes may therefore have consequences equivalent to unauthorized source code changes.

Shared configuration files must be protected against unauthorized modification and validated before operational distribution.

Refer to [Configuration files](Configuration-files) and [Release management](Release-management).

## Software supply chain security

The application depends on SecureCRT, Python, GnuPG and third-party Python packages.

The application automatically verifies, installs and maintains required Python packages.

This reduces manual maintenance but introduces a security dependency on external software repositories and package maintainers.

Relevant risks include:

- Compromised package releases.
- Vulnerable direct or transitive dependencies.
- Dependency confusion and typosquatting.
- Unauthorized package repository configuration.
- Unexpected changes to dependency behavior.

Managed Python dependencies are defined in `settings.json`.

New dependencies must provide a justified technical or operational benefit.

Unused dependencies should be removed where practical.

### Dependency protection

The following measures should be considered according to operational requirements:

- Approved and restricted package sources.
- Dependency vulnerability scanning.
- Explicit version constraints where required.
- Package integrity verification.
- Dependency inventories.
- Controlled evaluation of significant dependency changes.

Automatic dependency maintenance must not be considered a complete vulnerability management mechanism.

Dependency updates may change the application's effective execution environment without changing the application version.

Refer to [Release management](Release-management) for dependency compatibility and release considerations.

## Operational security

The application provides functionality capable of modifying multiple independent infrastructure systems.

Security-related operational requirements include:

- Verification of target devices and systems.
- Validation of user input and external data.
- Appropriate authorization.
- Confirmation of destructive operations.
- Controlled execution of bulk operations.
- Verification of actual operational outcomes.
- Safe handling of unsuccessful and partially completed operations.

Particular consideration must be given to factory default operations, firmware upgrades, infrastructure record removal and bulk configuration changes.

User confirmation does not replace authorization or validation of the intended operation.

### Partial execution

The application must not be assumed to provide transactional rollback across independent infrastructure systems.

An unsuccessful operation may leave changes applied to some systems while other changes remain incomplete.

The actual state of affected devices and systems must be established before an unsuccessful operation is repeated.

Refer to [Backup and recovery](Backup-and-recovery) for operational recovery procedures.

## Logging and accountability

Application logging supports troubleshooting and investigation of operational activities.

Logs must not unnecessarily expose:

- Passwords and private key passphrases.
- Authentication tokens.
- Private cryptographic keys.
- Multi-factor authentication codes.
- Decrypted credential resources.
- Sensitive infrastructure information.

Terminal output and API responses may contain sensitive information even when the application does not explicitly log credentials.

Diagnostic information must be reviewed before external distribution.

### Administrative accountability

Application logs should complement system-level audit records.

Relevant sources may include:

- Device authentication and command accounting.
- Cisco ISE administrative and TACACS+ logs.
- Infrastructure API audit logs.
- Passbolt activity logs.
- Directory service authentication logs.
- Git repository change history.

Local application logs must not automatically be considered tamper-resistant or authoritative audit records.

Log protection and retention must follow applicable organizational requirements.

## Information handling

Information processed by the application may include credentials, infrastructure configuration, network identifiers, operational records and personal account information.

Information must be handled according to its actual classification, sensitivity and applicable confidentiality requirements.

The application does not independently determine the formal information classification of processed information.

Only information required for the intended operational purpose should be retrieved, processed or retained.

Temporary files must be appropriately protected and removed when no longer required.

Deletion of temporary files does not necessarily guarantee irreversible erasure of their contents.

## Offline credential security

Offline credential access provides limited operational continuity when connectivity to Passbolt cannot be established.

> [!WARNING]
> Offline credential exports contain decrypted authentication information in plaintext JSON format.

The exports are not protected by Passbolt's ordinary resource encryption and authorization mechanisms.

Offline credential exports must therefore be:

- Created and accessed only by authorized personnel.
- Stored in appropriately protected locations.
- Protected against unauthorized disclosure and modification.
- Retained only for a justified operational purpose.
- Removed when no longer required.

Encryption of the storage location should be considered separately from encryption of the export itself.

The current plaintext export format does not provide independent cryptographic authenticity or integrity verification.

Only trusted exports should be used.

Offline access must not be used to circumvent target system authentication or authorization requirements.

An offline credential export is not a complete Passbolt backup.

Refer to [Credential management](Credential-management) for export and retrieval behavior and [Backup and recovery](Backup-and-recovery) for continuity considerations.

## External publication

The application separates environment-specific configuration from the Python source code to support portability and controlled external distribution.

This separation does not independently establish that source code or documentation is suitable for external publication.

Before publication, relevant material must be reviewed for:

- Credentials and private cryptographic material.
- Internal system addresses and identifiers.
- Environment-specific configuration.
- Sensitive infrastructure information.
- Protected operational procedures.
- Personal information.
- Sensitive diagnostic information.

The review must consider source code, comments, docstrings, configuration examples, documentation and relevant repository history.

### Git history

Removing sensitive information from the current revision does not necessarily remove it from previous commits, branches, tags, forks or local repository copies.

Suspected publication of credentials or cryptographic material must be evaluated as a potential information security incident.

Removing the published information alone may not be sufficient. Affected credentials or keys may require replacement.

Public documentation and internal operational documentation may require different levels of technical detail.

Refer to [Copyright and terms of use](Copyright-and-terms-of-use).

## Security-related design decisions

The application contains technical design decisions that provide operational benefits while introducing additional security considerations.

These decisions must remain visible and subject to review.

| Design decision | Operational benefit | Security consideration |
|---|---|---|
| Automatic acceptance of unknown SSH host keys | Simplifies device provisioning and connectivity. | Reduced assurance of initial device identity. |
| Runtime credential caching | Reduces repeated authentication. | Continued exposure of credentials in process memory. |
| Plaintext offline credential exports | Supports limited operational continuity. | Credential exposure and lack of independent cryptographic integrity verification. |
| Automatic Python dependency maintenance | Reduces manual software maintenance. | Software supply chain and compatibility risks. |
| Locally executed Python source code | Simplifies development and distribution. | Application-level restrictions may be bypassed through local modification. |
| Centralized file distribution | Simplifies operational deployment. | Unauthorized modification may affect multiple users. |
| Terminal-based automation | Supports a broad range of network devices. | Unexpected command output or timing may cause unintended behavior. |

The existence of a documented design decision does not establish formal risk acceptance.

### Security exceptions

Where a design decision deviates from applicable security requirements, the exception should document:

- The affected requirement.
- The operational justification.
- The associated security risk.
- Implemented compensating controls.
- Residual risk.
- Applicable approval or risk acceptance.
- Conditions for reconsideration.

Proposed compensating controls must not be represented as implemented controls until verified.

## Secure development and vulnerability management

Security-related functionality must be considered during development, testing and release preparation.

Static analysis, functional testing and dependency vulnerability assessment provide complementary forms of assurance.

Pylint, Mypy and Bandit are used during application development.

These tools do not independently establish that the application is free from vulnerabilities.

Identified vulnerabilities should be evaluated according to their exploitability, required privileges, information exposure and potential operational impact.

Security-related changes should be validated and documented through the established release process.

Refer to:

- [Development guidelines](Development-guidelines) for secure coding and static analysis.
- [Testing and validation](Testing-and-validation) for security-related testing.
- [Release management](Release-management) for controlled remediation and distribution.

## Security incidents

Suspected information security incidents must be handled according to applicable organizational incident management procedures.

Application-specific incident scenarios include:

- Unauthorized source code or configuration modification.
- Credential or private key exposure.
- Compromised software dependencies.
- Unauthorized administrative activity.
- Exposure of sensitive diagnostic information.
- Manipulation of offline credential exports.
- Unexpected infrastructure changes.

Depending on the incident, corrective actions may include restricting application distribution, preserving evidence, rotating credentials, investigating affected infrastructure and restoring trusted application components.

Restoring application files alone does not establish that the operational environment is secure.

Refer to [Backup and recovery](Backup-and-recovery).

## Security review

Significant application changes should be reviewed for their impact on:

- Authentication and authorization.
- Privileged access.
- Credential exposure.
- Communication security and cryptographic trust.
- Application and configuration integrity.
- Third-party dependencies.
- Operational safety and recovery.
- Logging and information handling.
- External publication.
- Existing security-related design decisions.

Security requirements, implemented controls, known limitations and proposed improvements must remain distinguishable in the documentation.

Specific responsibilities, risk acceptance and incident management authority must follow the applicable organizational governance model.

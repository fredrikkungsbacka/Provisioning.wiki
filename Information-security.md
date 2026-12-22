# Information security

## Overview

The Cisco Provisioning Script provides administrative functionality for managing network devices and supporting infrastructure systems.

Due to its access to sensitive information, privileged credentials and infrastructure management interfaces, the application must be treated as a security-critical administrative tool.

Information security is an integral part of the application's architecture, development, distribution, maintenance and operational use.

The application should be developed and operated in accordance with applicable information security requirements and organizational policies.

## Security objectives

The application's information security objectives are based on the following principles.

| Principle | Objective |
|---|---|
| Confidentiality | Protect information against unauthorized access and disclosure. |
| Integrity | Protect information, application functionality and infrastructure against unauthorized or unintended modification. |
| Availability | Maintain operational functionality and appropriate recovery capabilities. |
| Accountability | Support individual accountability and traceability of administrative activities. |

Security mechanisms should support these objectives without introducing unnecessary operational complexity.

## Security by design

Information security considerations must be incorporated throughout the application lifecycle rather than introduced exclusively through subsequent corrective measures.

The following principles apply:

- Security by design.
- Secure by default.
- Least privilege.
- Defense in depth.
- Separation of responsibilities.
- Separation of standard and privileged accounts.
- Explicit trust relationships.
- Controlled access to sensitive information.
- Minimization of persistent credential storage.
- Validation of external input.
- Secure handling of failures.
- Controlled recovery capabilities.

Security-related design decisions should be documented together with their rationale, limitations and operational implications.

## Trust boundaries

The application operates across multiple independent systems and security boundaries.

| Trust boundary | Security considerations |
|---|---|
| User workstation | Local execution environment, user identity and sensitive information. |
| SecureCRT | Terminal sessions, device access and application execution. |
| Application distribution | Integrity and authenticity of distributed files. |
| Passbolt | Credential retrieval, cryptographic authentication and resource authorization. |
| Network devices | Administrative access and configuration changes. |
| Infrastructure APIs | Authentication, authorization and data exchange. |
| GitHub | Source code, documentation and development history. |
| Teams and OneDrive | Operational distribution and environment-specific configuration. |
| External package repositories | Software supply chain and dependency integrity. |

Trust established within one system must not automatically be extended to another system.

Each integration should maintain appropriate authentication, authorization and communication security mechanisms.

## Authentication

Authentication establishes the identity of users and systems participating in operational workflows.

The application interacts with multiple independent authentication mechanisms, including:

- Windows user authentication.
- Active Directory authentication.
- Cisco ISE authentication.
- Passbolt cryptographic authentication.
- Multi-factor authentication.
- SSH authentication.
- Infrastructure API authentication.
- Token-based authentication.

Authentication mechanisms should be selected according to the requirements of the respective system.

Authentication failures must not result in unauthorized access or insecure fallback behavior.

## Authorization

Authorization determines which operational activities an authenticated user is permitted to perform.

The application implements menu-level authorization based on configured user group membership and operation-specific permission requirements.

Authorization must be evaluated independently of how an operation is initiated.

This includes:

- Interactive menu execution.
- Direct execution through script arguments.
- SecureCRT Button Bar execution.
- Developer and diagnostic functionality.

### Authorization boundaries

Application-level authorization complements rather than replaces authorization within target infrastructure systems.

| Authorization layer | Purpose |
|---|---|
| Application authorization | Determines which application operations a user may initiate. |
| Passbolt authorization | Determines which credential resources a user may access. |
| Device authorization | Determines which administrative commands a user may execute. |
| API authorization | Determines which infrastructure resources and operations a user may access. |
| File authorization | Determines access to application files, configuration and supporting information. |

Successful authorization at one layer does not establish authorization at another layer.

### Menu visibility

Menu visibility and authorization serve different purposes.

Hidden menu options may be excluded from the interactive user interface for operational, development or maintenance reasons.

Hiding a menu option must not be considered an access control mechanism.

Authorization must remain effective when operations are initiated directly.

### Application-level authorization limitations

The application is executed within a user-controlled Python environment.

Application-level authorization must therefore not be treated as the sole security boundary protecting administrative functionality.

Effective security must also be enforced through target system permissions, credential access controls, workstation security and controlled application distribution.

## Privileged access management

The application supports operational activities requiring different levels of administrative privilege.

Standard and privileged accounts must be maintained separately.

Privileged authentication information should only be used when required by the intended operation.

The following principles apply:

- Use individual administrative identities where supported.
- Avoid unnecessary use of privileged accounts.
- Apply least privilege to administrative permissions.
- Separate standard and administrative authentication information.
- Restrict access to shared privileged credentials.
- Avoid unnecessary persistence of privileged authentication information.
- Maintain appropriate traceability of administrative activities.
- Revoke administrative access when it is no longer authorized.

The application must not be used to circumvent established privileged access controls.

Refer to [Credential management](Credential-management).

## Credential security

Passbolt is the application's centralized credential management platform.

Authentication information must not be embedded in the Python source code or ordinary shared configuration files.

Credential handling should minimize unnecessary exposure, duplication and persistent storage.

### Credential storage

Different credential-related information requires different protection mechanisms.

| Information | Security consideration |
|---|---|
| Personal credentials | Maintained within the user's authorized Passbolt resources. |
| Shared credentials | Maintained within authorized shared Passbolt resources. |
| Private OpenPGP keys | Protected user-specific storage. |
| Private key passphrases | Must not be retained in an unprotected form. |
| Authentication tokens | Temporary handling within the application runtime. |
| Runtime credentials | Sensitive information retained in process memory. |
| Offline credential exports | Highly sensitive information requiring dedicated protection. |

Credential information must not be included in unauthorized application distributions, source code repositories or diagnostic information.

### Runtime credential handling

The application retains validated credentials in memory during execution to support subsequent operational activities.

Runtime credential caching reduces repeated authentication but introduces additional security considerations.

These include:

- Exposure through unauthorized access to process memory.
- Continued availability of previously retrieved credentials.
- Credential changes during an active application session.
- Delayed effects of credential revocation.
- Limitations associated with secure memory erasure in Python.

Runtime credential caching must not be considered equivalent to a protected persistent credential store.

Users should terminate application sessions when they are no longer required.

### Credential lifecycle

Credential creation, registration, retrieval, rotation, revocation and disposal must be handled according to applicable security requirements.

Revoking access to a credential resource in Passbolt does not necessarily invalidate credentials already retrieved, cached or exported.

Where credential exposure is suspected, the corresponding target system credentials may also require rotation or revocation.

Refer to [Credential management](Credential-management).

## Cryptographic security

The application uses cryptographic mechanisms to support authentication, communication security and certificate-related operations.

Cryptographic implementations should rely on established standards and maintained software libraries.

Custom cryptographic algorithms or protocols should not be introduced where established alternatives are available.

### OpenPGP

The Passbolt integration uses OpenPGP-based mechanisms for authentication and credential decryption.

GnuPG provides the underlying cryptographic functionality.

Relevant security mechanisms include:

- Private key protection.
- Public key fingerprint verification.
- Cryptographic authentication.
- Encryption and decryption.
- Signature verification.
- Temporary keyring isolation.

Unexpected changes to trusted cryptographic identities must be investigated before trust configuration is modified.

### Certificate and private key management

The application provides functionality for generating certificate signing requests, private keys and certificate packages.

Generated private keys and certificate packages containing private keys must be treated as sensitive information.

The following principles apply:

- Use approved cryptographic algorithms and parameters.
- Protect generated private keys against unauthorized access.
- Protect certificate packages containing private keys.
- Avoid unnecessary duplication of private key material.
- Do not expose private keys through ordinary application logs.
- Verify generated certificate information before operational use.
- Handle obsolete key material according to applicable requirements.

Certificate-related functionality must remain compatible with applicable organizational cryptographic requirements.

### Cryptographic agility

Cryptographic requirements evolve over time.

The application should support controlled adaptation to changes in:

- Approved cryptographic algorithms.
- Minimum key sizes.
- Certificate requirements.
- Protocol requirements.
- Cryptographic library compatibility.
- Key management practices.
- Post-quantum cryptographic standards.

Cryptographic functionality should be structured to minimize unnecessary dependencies on individual algorithms or implementations.

## Communication security

Communication with network devices and infrastructure systems should use secure and authenticated protocols wherever supported.

### HTTPS and TLS

Infrastructure API communication should use HTTPS with appropriate TLS certificate verification.

Certificate verification provides assurance that communication is established with the intended service.

Certificate validation failures should be investigated rather than resolved by disabling verification.

Relevant considerations include:

- Trusted certificate authorities.
- Certificate validity.
- Hostname verification.
- Certificate chain validation.
- Supported TLS versions.
- Appropriate cryptographic parameters.

TLS certificate verification is mandatory for the application's normal Passbolt integration.

Any exceptions affecting other integrations should be documented and evaluated according to their security implications.

### SSH

SSH provides encrypted communication with network devices.

SSH server identity verification is an important mechanism for protecting against unauthorized interception and impersonation.

The operational SecureCRT configuration intentionally enables automatic acceptance of previously unknown SSH host keys to facilitate automated provisioning and administrative workflows.

This is a deliberate operational trade-off rather than a generally recommended SSH security configuration.

Automatic acceptance of previously unknown host keys reduces assurance that an initial connection has been established with the intended device.

Compensating controls should therefore be considered, including:

- Controlled administrative network access.
- Network segmentation.
- Verification of target device identity.
- Validation of expected device addresses.
- Restricted administrative access.
- Investigation of unexpected host key changes.
- Verification of device identity through independent information where practical.

Unexpected SSH host key changes must not be automatically treated as legitimate.

### Serial console communication

Serial console communication provides direct access to network devices.

Serial connectivity does not inherently establish user authorization or target device identity.

Security considerations include:

- Physical access control.
- Correct identification of the connected device.
- Protection against unauthorized console access.
- Verification before destructive operations.
- Protection of terminal output and logs.

Direct console access must be handled as privileged administrative access.

## Network security

The application depends on connectivity to network devices and supporting infrastructure systems.

Administrative connectivity should be restricted to authorized users, workstations and network environments.

Relevant security principles include:

- Network segmentation.
- Restricted management interfaces.
- Controlled administrative access.
- Appropriate firewall policies.
- Least-privilege network connectivity.
- Protection of infrastructure management services.
- Monitoring of administrative communication.

The application should not require unnecessary exposure of administrative interfaces to untrusted networks.

The application does not replace network-level security controls.

## Application integrity

The integrity of the application and its supporting files is essential because the application performs privileged administrative activities.

Unauthorized modification of application source code or configuration may affect both information security and infrastructure availability.

### Source code integrity

The application source code should be maintained through controlled version management.

Relevant controls include:

- Restricted repository modification permissions.
- Individual developer identities.
- Traceable source code changes.
- Review of significant changes.
- Identification of released versions.
- Preservation of validated historical versions.
- Protection against unauthorized modification.

Where appropriate, signed commits, signed tags or cryptographically verified release artifacts may provide additional integrity assurance.

### Distribution integrity

The operational application is distributed through the Network Team's shared document library.

Modification permissions should be restricted to authorized maintainers.

Operational users should obtain the application from the designated distribution location.

Distribution mechanisms should support:

- Identification of the intended application version.
- Protection against unauthorized replacement.
- Compatibility between source code and configuration files.
- Controlled introduction of updates.
- Recovery of previously validated versions.

File synchronization alone does not establish the authenticity or integrity of distributed application files.

### Configuration integrity

Shared configuration files directly influence operational application behavior.

Unauthorized or incorrect modifications may affect:

- Network device configuration.
- Target system selection.
- IP address allocation.
- VLAN configuration.
- Authentication.
- Authorization.
- Credential resource selection.
- Certificate trust.
- Dependency management.

Configuration files must therefore be protected against unauthorized modification and validated before operational use.

Refer to [Configuration files](Configuration-files) and [Release management](Release-management).

## Software supply chain security

The application depends on third-party software and Python packages.

These dependencies introduce security and compatibility considerations that extend beyond the application's own source code.

### Software sources

Software and dependencies should originate from trusted and approved sources.

This includes:

- SecureCRT.
- Python.
- GnuPG.
- USB serial adapter drivers.
- Python packages.
- Supporting scripts.
- Certificate trust files.

Software obtained from unauthorized or unverified sources must not be introduced into the operational environment.

### Python dependency management

The application automatically verifies, installs and maintains required Python packages.

Automatic dependency maintenance supports operational compatibility and access to security updates but also introduces supply chain risks.

Relevant risks include:

- Compromised package releases.
- Malicious dependencies.
- Dependency confusion.
- Typosquatting.
- Vulnerable transitive dependencies.
- Unexpected package behavior.
- Compatibility regressions.
- Unauthorized package repository configuration.

Dependency definitions should be centrally maintained and restricted to packages required by the application.

Changes to dependency definitions should be reviewed before operational distribution.

### Dependency integrity

Where practical, additional dependency protection mechanisms should be considered.

Examples include:

- Approved package repositories.
- Restricted package sources.
- Explicit package version requirements.
- Cryptographic package hash verification.
- Dependency vulnerability scanning.
- Dependency inventories.
- Software Bills of Materials (SBOMs).
- Controlled evaluation of significant dependency changes.

Automatic package updates must not be considered a complete vulnerability management or supply chain security mechanism.

### Dependency minimization

Third-party dependencies should only be introduced when they provide a justified functional or technical benefit.

Unused dependencies should be removed where practical.

Reducing unnecessary dependencies reduces application complexity and potential attack surface.

Refer to [Release management](Release-management) and [Development guidelines](Development-guidelines).

## Secure development

Information security must be considered throughout application development.

Development practices should reduce the likelihood of introducing vulnerabilities, unintended behavior or unauthorized access.

### Secure coding principles

The following principles apply:

- Validate external input.
- Validate configuration structures.
- Validate API responses.
- Handle unexpected data safely.
- Avoid unnecessary execution of dynamically constructed commands.
- Restrict file operations to intended locations.
- Protect sensitive temporary files.
- Avoid hardcoded credentials.
- Avoid unnecessary exposure of sensitive information.
- Use maintained cryptographic libraries.
- Handle exceptions appropriately.
- Preserve authorization checks.
- Avoid insecure fallback behavior.
- Minimize unnecessary dependencies.

Security-related code should remain understandable, maintainable and suitable for review.

### Static code analysis

Static analysis is used to identify potential implementation issues and security weaknesses.

| Tool | Purpose |
|---|---|
| Pylint | Code quality, implementation issues and maintainability. |
| Mypy | Type consistency and potential data handling errors. |
| Bandit | Identification of potentially insecure Python code patterns. |

Static analysis findings should be evaluated according to their technical and operational context.

Suppressions must be justified and documented where appropriate.

Static analysis does not establish that the application is free from vulnerabilities.

### Security testing

Security-related functionality should be validated through representative functional testing.

Testing should consider:

- Authentication failures.
- Authorization failures.
- Direct execution of restricted operations.
- Invalid input.
- Unexpected API responses.
- Invalid configuration.
- Certificate validation failures.
- Cryptographic verification failures.
- Sensitive information exposure.
- Temporary file handling.
- Credential retrieval and cleanup.
- Offline credential handling.
- Dependency-related failures.

Testing must consider both expected functionality and unsuccessful execution paths.

Refer to [Testing and validation](Testing-and-validation).

## Input validation

The application processes information originating from multiple sources.

These include:

- User input.
- Script arguments.
- Configuration files.
- Network device output.
- Infrastructure API responses.
- Imported files.
- Passbolt resources.
- Offline credential exports.

External information must not automatically be considered trustworthy.

Validation should consider:

- Expected data types.
- Required values.
- Allowed values.
- Data structures.
- Input length.
- Character restrictions.
- Identifier uniqueness.
- File format.
- Operational context.

Validation of syntax alone does not establish that an input is operationally appropriate or authorized.

### Command construction

The application constructs commands for execution against network devices and supporting systems.

Values incorporated into commands must be validated according to their intended context.

Particular consideration should be given to preventing unintended command execution through malformed or unexpected input.

Bulk operations that intentionally accept administrative commands must remain restricted to authorized users and controlled operational procedures.

## Operational safety

Information security includes protection against unintended administrative changes and operational disruption.

The application provides functionality capable of modifying network devices and infrastructure system records.

Operational workflows should therefore consider:

- Verification of target devices.
- Validation of configuration parameters.
- Appropriate user confirmation.
- Identification of destructive operations.
- Verification of prerequisites.
- Controlled execution.
- Verification of operational outcomes.
- Handling of partially completed operations.
- Recovery capabilities.

### Destructive operations

Operations with potentially significant consequences require particular consideration.

Examples include:

- Factory default of network devices.
- Removal of infrastructure system records.
- Bulk configuration changes.
- Firmware upgrades.
- Changes to management connectivity.
- Changes to authentication configuration.
- Removal or modification of network interfaces.

Confirmation dialogs should provide sufficient information for users to understand the intended operation.

User confirmation does not replace authorization or operational validation.

### Partial execution

Operations involving multiple independent infrastructure systems may fail after some changes have already been applied.

The application must not be assumed to provide transactional rollback across independent systems.

Following unsuccessful execution, the actual state of affected systems must be established before the operation is repeated.

Refer to [Backup and recovery](Backup-and-recovery).

## Logging and traceability

Logging supports operational troubleshooting, accountability and security incident investigation.

Relevant information may include:

- Application version.
- Execution timestamp.
- Selected operation.
- Target device or system.
- Operational status.
- Error information.
- Configuration changes.
- Infrastructure API response status.

Logging should be proportionate to operational and security requirements.

### Sensitive information in logs

Logs must not unnecessarily expose:

- Passwords.
- Authentication tokens.
- Private cryptographic keys.
- Private key passphrases.
- Multi-factor authentication codes.
- Decrypted credential resources.
- Sensitive personal information.
- Protected infrastructure information.

Terminal output and API responses may contain sensitive information even when the application does not explicitly log authentication information.

Diagnostic information must therefore be reviewed before it is shared.

### Administrative accountability

The application should support individual accountability through the use of individual identities where supported.

Administrative activity may also be recorded by supporting infrastructure systems, including:

- Device authentication and command accounting.
- Cisco ISE administrative and TACACS+ logs.
- Infrastructure API audit logs.
- Passbolt activity logs.
- Directory service authentication logs.
- Repository change history.

The application's local logs should complement rather than replace system-level audit logging.

### Log protection

Operational logs should be protected against unauthorized access, modification and disclosure.

Local application logs must not automatically be considered tamper-resistant audit records.

Where authoritative audit records are required, appropriate centralized or independently protected logging mechanisms should be used.

Log retention must follow applicable information management and security requirements.

## Information handling

The application processes information associated with municipal IT infrastructure.

Information sensitivity depends on its contents, context and potential consequences of unauthorized disclosure.

Relevant information may include:

| Information category | Examples |
|---|---|
| Authentication information | Passwords, tokens and private keys. |
| Infrastructure information | Network addresses, topology and device identifiers. |
| Configuration information | VLAN definitions, network parameters and system settings. |
| Operational information | Device status, command output and monitoring information. |
| Personal information | Usernames, account identifiers and authentication records. |
| Development information | Source code, architectural decisions and known limitations. |

Information must be handled according to applicable classification, confidentiality and information security requirements.

The application does not independently determine the formal information classification of the information it processes.

### Data minimization

The application should retrieve, process and retain only information required for its intended operational purpose.

Unnecessary collection, duplication and retention should be avoided.

This principle applies to:

- API responses.
- Credential resources.
- Operational logs.
- Diagnostic information.
- Temporary files.
- User-specific information.
- Exported data.

### Temporary information

Temporary files and runtime data may contain sensitive information.

Temporary resources should be:

- Created only when required.
- Protected against unauthorized access.
- Isolated from unrelated application data where practical.
- Removed when no longer required.
- Considered during abnormal termination and recovery.

Deletion of temporary files does not necessarily guarantee irreversible erasure of their contents.

## Offline credential security

Offline credential access provides limited operational continuity during Passbolt connectivity disruptions.

This functionality introduces additional information security considerations because exported credentials are no longer protected by Passbolt's ordinary resource encryption and authorization mechanisms.

> [!WARNING]
> Offline credential exports contain decrypted authentication information and must be treated as highly sensitive information.

Offline credential handling must consider:

- Explicit authorization.
- Trusted export origin.
- Restricted access.
- Appropriate encryption at rest.
- Protection against unauthorized modification.
- Credential currency.
- Controlled retention.
- Secure disposal.
- Incident response following suspected exposure.

Offline credential access must not be used to circumvent normal authentication or authorization requirements.

An offline credential export must not be treated as an ordinary configuration file or a complete backup of Passbolt.

Refer to [Credential management](Credential-management) and [Backup and recovery](Backup-and-recovery).

## Source code and external publication

The application architecture separates environment-specific configuration from the Python source code.

This separation supports portability and controlled external publication of selected application components.

However, separation of configuration and source code does not automatically establish that the source code is suitable for external distribution.

### Publication review

Before external publication, relevant material should be reviewed for:

- Hardcoded credentials.
- Private cryptographic material.
- Internal system addresses.
- Sensitive infrastructure identifiers.
- Environment-specific configuration.
- Internal operational procedures.
- Sensitive comments and docstrings.
- Security-related implementation details.
- Diagnostic information.
- Personal information.
- Protected organizational information.

The review should include source code, configuration examples, documentation, release artifacts and relevant historical repository content.

### Git history

Removing sensitive information from the current source code does not necessarily remove it from repository history.

Sensitive information may remain accessible through:

- Previous commits.
- Branches.
- Tags.
- Repository forks.
- Release artifacts.
- Cached copies.
- Local repository clones.

Suspected publication of authentication information must be evaluated as a potential security incident.

Removing the published information alone may not be sufficient.

Affected credentials, tokens or cryptographic keys may require revocation or replacement.

### Documentation security

Application documentation must be evaluated according to the same information handling principles as source code.

Documentation should explain application behavior without unnecessarily exposing protected infrastructure information.

Publicly available documentation and internal operational documentation may require different levels of technical detail.

Refer to [Copyright and terms of use](Copyright-and-terms-of-use).

## Vulnerability management

The application and its supporting components should be included in applicable vulnerability management activities.

Relevant areas include:

- Python source code.
- Python dependencies.
- SecureCRT.
- Python runtime.
- GnuPG.
- Supporting software.
- Cryptographic mechanisms.
- Infrastructure integrations.
- Configuration structures.
- Application distribution mechanisms.

Identified vulnerabilities should be evaluated according to their potential impact and exploitability within the operational environment.

### Vulnerability assessment

Assessment should consider:

- Affected functionality.
- Required access.
- Exposure to untrusted input.
- Available privileges.
- Potential information disclosure.
- Potential infrastructure modification.
- Operational impact.
- Existing compensating controls.
- Availability of corrective measures.

Vulnerability severity should not be determined solely by automated analysis results.

### Remediation

Corrective actions may include:

- Source code changes.
- Dependency updates.
- Configuration changes.
- Credential rotation.
- Removal of unsupported functionality.
- Restriction of affected operations.
- Changes to access controls.
- Introduction of additional security mechanisms.

Security-related changes should be validated and documented through the established release management process.

Refer to [Release management](Release-management).

## Security exceptions

Operational requirements may occasionally justify deviations from generally recommended security practices.

Such deviations must be evaluated rather than introduced without consideration of their consequences.

A security exception should document:

- The affected security principle.
- The operational requirement.
- The reason for the deviation.
- Associated security risks.
- Existing compensating controls.
- Residual risk.
- Applicable approval or risk acceptance.
- Conditions for reconsideration.

A documented exception does not automatically establish that the associated risk is acceptable.

Exceptions should be reviewed when relevant functionality, technology or security requirements change.

Examples of areas requiring particular consideration include:

- Automatic acceptance of previously unknown SSH host keys.
- Plaintext offline credential exports.
- Runtime caching of privileged credentials.
- Automatic installation and maintenance of third-party dependencies.
- Administrative command execution through terminal automation.

## Security incident management

Suspected information security incidents involving the application must be handled according to applicable organizational incident management procedures.

Examples include:

- Unauthorized application modification.
- Unauthorized configuration modification.
- Credential exposure.
- Private key exposure.
- Unauthorized administrative activity.
- Compromised software dependencies.
- Unauthorized repository access.
- Exposure of sensitive operational logs.
- Unexpected infrastructure changes.
- Suspected manipulation of offline credential exports.

### Initial response

Depending on the nature of the incident, initial response activities may include:

1. Stop affected application execution where appropriate.
2. Prevent further distribution of potentially compromised files.
3. Identify affected application versions and components.
4. Preserve relevant evidence.
5. Establish the potential scope of exposure.
6. Restrict affected administrative access.
7. Revoke or rotate exposed authentication information.
8. Investigate affected infrastructure systems.
9. Report the incident through established procedures.
10. Restore functionality from trusted and validated sources.

Incident response activities must consider the need to preserve evidence and avoid unnecessary operational disruption.

### Recovery following a security incident

Recovery must not rely exclusively on restoring previous application files.

Additional activities may be required, including:

- Verification of source code integrity.
- Verification of configuration integrity.
- Validation of software dependencies.
- Replacement of cryptographic material.
- Credential rotation.
- Verification of repository permissions.
- Investigation of administrative activity.
- Validation of affected infrastructure configuration.

Recovery should establish an appropriate level of confidence in the integrity and security of the operational environment.

Refer to [Backup and recovery](Backup-and-recovery).

## Security responsibilities

Information security is a shared responsibility involving application maintainers, operational users and owners of supporting systems.

| Responsibility area | Expected responsibility |
|---|---|
| Application development | Maintain secure and reviewable application functionality. |
| Application maintenance | Evaluate vulnerabilities, compatibility and security-related changes. |
| Operational distribution | Protect application and configuration integrity. |
| Credential management | Maintain authorized access and appropriate credential protection. |
| Operational use | Perform authorized activities and protect sensitive information. |
| Infrastructure systems | Maintain system-level authentication, authorization and security controls. |
| Workstation management | Maintain a protected and supported execution environment. |
| Information security | Establish applicable security requirements and risk management practices. |
| Incident management | Coordinate investigation, response and recovery. |

Specific responsibilities and decision-making authority must follow the applicable organizational governance and operational management model.

## Security review checklist

The following checklist should be considered when introducing significant application changes.

### Authentication and authorization

- [ ] Authentication mechanisms evaluated.
- [ ] Authorization requirements identified.
- [ ] Direct execution authorization verified.
- [ ] Least privilege considered.
- [ ] Privileged account usage justified.

### Information protection

- [ ] Sensitive information identified.
- [ ] Credential exposure evaluated.
- [ ] Temporary file handling evaluated.
- [ ] Logging reviewed for sensitive information.
- [ ] Persistent storage requirements evaluated.
- [ ] Information classification requirements considered.

### Communication and cryptography

- [ ] Communication security evaluated.
- [ ] Certificate verification maintained.
- [ ] Cryptographic mechanisms reviewed.
- [ ] Trust configuration changes evaluated.
- [ ] Private key handling verified.

### Application and dependency integrity

- [ ] Source code changes reviewed.
- [ ] Configuration changes validated.
- [ ] New dependencies justified.
- [ ] Dependency security implications evaluated.
- [ ] Applicable static analysis completed.
- [ ] Distribution integrity considered.

### Operational security

- [ ] Destructive operations identified.
- [ ] Input validation verified.
- [ ] Failure scenarios evaluated.
- [ ] Partial execution considered.
- [ ] Recovery capabilities evaluated.
- [ ] Security exceptions documented.

### Documentation and publication

- [ ] Security-related documentation updated.
- [ ] Relevant changelog entries prepared.
- [ ] External publication reviewed where applicable.
- [ ] Required user actions documented.
- [ ] Identified residual risks evaluated.

The checklist should be adapted to the scope, complexity and security implications of the individual change.

## Continuous improvement

Information security requirements, threats and operational environments evolve over time.

The application's security architecture and operational practices should therefore be reviewed and improved continuously.

Security incidents, vulnerability findings, operational experience and changes to supporting technologies should contribute to improvements in:

- Application architecture.
- Authentication and authorization.
- Credential management.
- Cryptographic security.
- Software supply chain security.
- Secure development practices.
- Operational safety.
- Logging and traceability.
- Information handling.
- Recovery capabilities.

The objective is to maintain a secure, reliable and operationally sustainable administrative application.

## Related documentation

| Page | Description |
|---|---|
| [Architecture](Architecture) | Security-related architecture and design decisions. |
| [Credential management](Credential-management) | Authentication, credential handling and cryptographic operations. |
| [Configuration files](Configuration-files) | Configuration integrity and information protection. |
| [Development guidelines](Development-guidelines) | Secure and maintainable development practices. |
| [Testing and validation](Testing-and-validation) | Functional and security-related validation. |
| [Release management](Release-management) | Controlled changes and secure application distribution. |
| [Backup and recovery](Backup-and-recovery) | Operational continuity and secure recovery. |
| [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) | Operational issues and diagnostic information. |
| [Copyright and terms of use](Copyright-and-terms-of-use) | Authorized use and external distribution. |
| [References](References) | Technical standards and supporting documentation. |

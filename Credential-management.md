# Credential management

## Overview

The Cisco Provisioning Script uses Passbolt as its centralized credential management platform.

Credential management is designed to provide controlled access to authentication information required by operational workflows while minimizing unnecessary storage, duplication and exposure of sensitive information.

The credential management architecture supports:

- Centralized credential storage.
- Personal and shared credential resources.
- Separation of standard and privileged accounts.
- OpenPGP-based authentication and decryption.
- Multi-factor authentication.
- Credential retrieval through the Passbolt API.
- Runtime credential caching.
- Controlled offline credential access.
- Export of shared credential resources for operational continuity.

Credential management is logically separated from the operational functions that use authentication information.

## Design principles

The following principles apply to credential management:

- Credentials must not be embedded in the Python source code.
- Passbolt is the authoritative source of centrally managed credentials.
- Personal and shared credentials must be logically separated.
- Standard and privileged accounts must be maintained separately.
- Credentials should only be retrieved when required.
- Authentication information must be validated before use.
- Sensitive information must not be unnecessarily retained.
- Authentication failures must not result in insecure fallback behavior.
- Offline credential access must require a deliberate user action.
- Credential handling must support operational continuity without unnecessarily compromising information security.

## Credential architecture

The application distinguishes between the following categories of authentication information:

| Category | Purpose |
|---|---|
| Passbolt identity | Identification of the individual Passbolt user. |
| Passbolt private key | Cryptographic authentication and decryption. |
| Private key passphrase | Protection and unlocking of the user's private key. |
| Multi-factor authentication | Additional authentication required by Passbolt. |
| Personal credentials | Individual authentication information for supporting infrastructure systems. |
| Shared credentials | Authentication information associated with network devices and operational functionality. |
| Authentication tokens | Temporary authorization for communication with the Passbolt API. |

These categories have different security requirements and must not be treated as interchangeable.

## Passbolt prerequisites

Before using Passbolt-related functionality, the following prerequisites must be fulfilled:

- A valid Passbolt user account.
- Access to the required personal and shared resources.
- An exported Passbolt private key.
- The corresponding private key passphrase.
- Access to the configured multi-factor authentication mechanism, where required.
- A supported GnuPG installation.
- Network connectivity to Passbolt.
- Valid TLS certificate trust.

Refer to [Installation](Installation) and [Requirements](Requirements).

## Personal credentials

Each user must maintain four personal credential resources in Passbolt.

These resources must be created within the user's private workspace.

### Required resources

| Resource name | Purpose |
|---|---|
| `AD User` | Standard Active Directory account. |
| `AD Admin` | Privileged Active Directory account. |
| `ISE User` | Standard Cisco ISE account. |
| `ISE Admin` | Privileged Cisco ISE account. |

Resource names must match the expected names exactly.

Each resource must contain the username and password associated with the corresponding account.

The application identifies these resources by their names and personal resource classification.

Unrelated personal resources are not used as provisioning credentials.

### Account separation

Standard and privileged accounts are maintained separately to support least privilege and controlled administrative access.

Operational functions should use the credential category appropriate to their intended purpose.

Privileged credentials should only be used when the operation requires administrative permissions.

The availability of privileged credentials does not itself authorize a user to perform a privileged operation.

### Credential maintenance

Users are responsible for ensuring that their personal credential resources remain accurate and current.

When an Active Directory or Cisco ISE password is changed, the corresponding Passbolt resource must also be updated.

The application evaluates available credential modification information and may display a reminder concerning password maintenance.

> [!IMPORTANT]
> Changing a password in an external infrastructure system does not automatically update the corresponding resource in Passbolt.

Outdated credential resources may cause authentication failures and potentially contribute to account lockouts.

## Shared credentials

Shared credentials provide authentication information required by operational workflows and network device management.

The application retrieves device-related credentials from a designated Passbolt folder.

The folder identifier is maintained in the application's environment-specific configuration.

### Resource identification

Device credential resources are identified through a combination of:

- Membership in the configured Passbolt folder.
- Resource metadata.
- A description-based credential identifier.

The description identifier is used to associate the credential with its intended application functionality.

Description identifiers must therefore be unique within the configured device credential collection.

Duplicate identifiers are rejected to prevent ambiguous credential selection.

### Credential types

Shared credentials may contain different types of authentication information.

| Type | Description |
|---|---|
| Username and password | Authentication information associated with a specific account. |
| Password-only secret | Authentication information that does not require an associated username. |

The application converts retrieved resources into an internal credential structure appropriate to their intended use.

The structure and naming of shared resources must remain consistent with the requirements of the operational functions that consume them.

Changes to shared resource identifiers should be coordinated with corresponding application changes.

## Passbolt identity management

The application maintains the user's Passbolt identity separately from authentication secrets.

The Passbolt user identifier is resolved during authentication and may be retained in `personalsettings.json` for subsequent use.

This reduces the need for repeated manual identification.

The stored user identifier is not a substitute for authentication.

Access to Passbolt still requires successful cryptographic authentication and any additional authentication required by the server.

User-specific identity information must not be included in the shared application distribution.

Refer to [Configuration files](Configuration-files).

## Private key management

Passbolt authentication and credential decryption depend on the user's OpenPGP private key.

The private key must be exported from Passbolt and made available to the application according to the installation instructions.

### Private key protection

The exported private key is sensitive cryptographic material.

The following principles apply:

- Store the private key in an appropriately protected user-specific location.
- Do not include private keys in shared application files.
- Do not distribute private keys to other users.
- Do not upload private keys to source code repositories.
- Do not store the private key passphrase together with the private key in an unprotected form.
- Replace exported key material when the corresponding Passbolt key changes.
- Remove obsolete key copies in accordance with applicable information security requirements.

Possession of the private key and its corresponding passphrase may enable access to sensitive credential information.

### Private key updates

The exported private key must remain consistent with the user's current Passbolt cryptographic identity.

A new export may be required following:

- Private key replacement.
- Account recovery.
- Changes to private key protection.
- Changes affecting the exported key material.

Refer to [Installation](Installation) for the private key export procedure.

## GnuPG integration

The application uses GnuPG through the `python-gnupg` package to perform OpenPGP operations.

GnuPG provides functionality required for:

- Private key import.
- Public key import.
- Cryptographic authentication.
- Encryption.
- Decryption.
- Signature verification.
- Key fingerprint verification.

### GnuPG compatibility

The application verifies that the installed GnuPG version meets its minimum supported version requirement.

An unsupported GnuPG installation prevents the affected Passbolt authentication workflow from proceeding.

Changes to GnuPG or its Python integration must be evaluated through representative functional and security testing.

### Temporary keyring

The application creates a temporary GnuPG home directory for Passbolt-related cryptographic operations.

Required keys are imported into this temporary environment.

This approach provides separation from the user's ordinary GnuPG keyring and reduces unintended persistent changes to the workstation's cryptographic environment.

Automatic retrieval and import of external OpenPGP keys are disabled.

Required public keys are retrieved and processed through the application's controlled Passbolt integration.

### Cleanup

The temporary GnuPG environment is intended to be removed when the Passbolt authentication session is closed.

Cleanup mechanisms are also registered for application termination.

Unexpected process termination or operating system failures may prevent normal cleanup.

Temporary keyring handling must therefore not be considered a guarantee that cryptographic material can never remain on disk.

## Passbolt authentication

The application uses the Passbolt API and OpenPGP-based authentication mechanisms to establish an authenticated session.

Authentication is performed when credential-related functionality requires access to Passbolt.

### Authentication sequence

The authentication process includes the following activities:

1. Verify the Passbolt configuration.
2. Verify connectivity and TLS certificate trust.
3. Identify the user's exported private key.
4. Request the private key passphrase.
5. Initialize a temporary GnuPG environment.
6. Import the user's private key.
7. Resolve the user's Passbolt identity.
8. Retrieve and verify the Passbolt server's public key.
9. Perform the cryptographic authentication exchange.
10. Establish an authenticated API session.
11. Complete multi-factor authentication where required.
12. Retrieve the required credential resources.
13. Validate the retrieved credential collection.
14. Make the validated credentials available to operational functions.

Authentication must complete successfully before retrieved credentials are accepted for operational use.

### Server identity verification

The application verifies the Passbolt server's identity through multiple mechanisms.

These include:

- HTTPS communication.
- TLS certificate verification.
- Validation of the configured server key fingerprint.
- Cryptographic verification during the authentication exchange.

TLS certificate verification must be enabled.

The Passbolt server's OpenPGP key must match the expected fingerprint maintained in the application configuration.

Unexpected changes to the server's cryptographic identity must be investigated before the configured trust information is updated.

### TLS certificate verification

The application does not permit the normal Passbolt credential retrieval workflow to proceed with TLS certificate verification disabled.

The configured certificate trust information must be valid and appropriate for the intended Passbolt server.

Connectivity and certificate validation failures must be investigated rather than resolved by disabling verification.

## Multi-factor authentication

The application supports additional authentication requirements imposed by Passbolt.

Where time-based one-time password authentication is required, the user is prompted to provide a valid TOTP code.

The authentication code is used to complete the required authentication step.

The following principles apply:

- Multi-factor authentication requirements must not be bypassed.
- Authentication codes must not be retained unnecessarily.
- Authentication failures must be reported appropriately.
- User cancellation must terminate the affected authentication workflow.
- Authentication attempts must remain consistent with the requirements imposed by Passbolt.

Successful cryptographic authentication does not necessarily establish that all additional authentication requirements have been fulfilled.

## API session management

The Passbolt integration uses authenticated API communication to retrieve resource information and encrypted credential data.

Temporary access and refresh tokens are used to maintain the authenticated API session.

### Token management

The application supports renewal of authentication tokens when required.

Token management should ensure that:

- Expired access tokens are not treated as valid.
- Token renewal occurs through the intended authentication mechanism.
- Unexpected authentication responses are rejected.
- Authentication tokens are not unnecessarily exposed.
- Tokens are not written to ordinary application logs.

### Session termination

Passbolt-related session resources should be released when they are no longer required.

Session cleanup includes applicable HTTP session resources, temporary cryptographic environments and authentication state.

The lifecycle of the Passbolt API session is distinct from the lifecycle of credentials already retrieved into application memory.

Closing the Passbolt API session does not necessarily remove credentials from the application's runtime credential collection.

## Passbolt resource compatibility

The application supports credential resources using Passbolt version 4 and version 5 resource formats.

The integration accommodates differences in resource representation, metadata handling and encrypted secret structures.

### Resource metadata

Depending on the resource format, metadata may be available directly or require cryptographic decryption.

Metadata may include information such as:

- Resource name.
- Username.
- Description.
- Resource type.
- Folder association.
- Resource identifiers.

The application processes metadata according to the resource format before determining whether a resource is relevant to the requested functionality.

### Encrypted secrets

Credential secrets are retrieved separately from resource metadata.

The application decrypts the secret using the appropriate cryptographic key material and verifies relevant resource information.

Supported secret representations include:

- Password-only plaintext following successful decryption.
- Structured credential data.
- Passbolt version 5 secret data structures.

Unexpected or unsupported secret structures are rejected.

### Signature verification

Cryptographic verification is performed during secret decryption.

Personal and shared resources may require different signing keys.

The application identifies the expected signer using available resource and secret information.

Where required, the relevant public key is retrieved through the Passbolt integration.

Resources that cannot be cryptographically verified must not be accepted as valid operational credentials.

## Credential retrieval

Credential retrieval is initiated when an operational function requires access to authentication information.

The application retrieves the required personal credentials and the configured collection of device credentials.

Unrelated resources are excluded where they can be identified without processing their encrypted contents.

Resources that cannot be interpreted are not used as valid credentials.

The application must successfully retrieve and validate the required credential collection before making it available to operational functions.

### Credential validation

Retrieved credential information is validated before being added to the application's runtime credential collection.

Validation includes applicable checks of:

- Credential structure.
- Required personal credential resources.
- Required device credential resources.
- Username values.
- Password values.
- Expected data types.
- Credential modification information.
- Duplicate identifiers.
- Unsupported or invalid characters.

Validation of credential structure does not establish that the corresponding username and password will successfully authenticate against the target infrastructure system.

Target system authentication remains a separate operational step.

## Runtime credential caching

Validated credentials are retained in application memory to support subsequent operational functions during the same script execution.

This reduces repeated authentication against Passbolt and repeated requests for the user's private key passphrase.

The runtime credential collection distinguishes between personal and device-related credentials.

Once a valid credential collection is available, subsequent operations may reuse it without initiating a new Passbolt authentication workflow.

### Cache limitations

Runtime credential caching introduces several considerations:

- Credentials may become outdated during a long-running application session.
- Password changes in Passbolt are not necessarily reflected immediately in an existing runtime collection.
- Changes to resource permissions may not immediately affect credentials already retrieved.
- Closing a SecureCRT dialog does not necessarily terminate the script or clear its credential collection.
- Credentials retained in process memory remain sensitive information.

Restarting the script allows a new credential collection to be retrieved when required.

Runtime credential caching must not be considered equivalent to secure persistent credential storage.

Python does not provide a general guarantee of immediate and complete erasure of sensitive values from process memory.

## Offline credential access

Offline credential access provides limited operational continuity when the application cannot establish the required connection to Passbolt.

Offline functionality is intended as a controlled fallback rather than an alternative to normal credential management.

### Offline activation

The application first attempts to verify connectivity to the configured Passbolt server.

If the connectivity check fails, the user is informed of the failure.

The user must then explicitly confirm whether a trusted local offline export should be used.

Offline credential data is not automatically imported.

Authentication failures during an otherwise available online Passbolt session do not automatically initiate the offline workflow.

### Offline prerequisites

Offline credential access requires:

- A previously generated compatible credential export.
- Access to the trusted local export file.
- Valid device credentials within the export.
- Knowledge of the required personal account usernames and passwords.
- Authorization to perform the intended operational activity.

The availability of an offline export does not establish that its contents remain current.

### Offline execution

The offline workflow consists of the following steps:

1. Detect unsuccessful connectivity verification against Passbolt.
2. Inform the user of the connectivity failure.
3. Request explicit confirmation to use an offline export.
4. Allow the user to select a trusted JSON export file.
5. Read and validate the exported device credentials.
6. Request the username and password for `ISE User`.
7. Request the username and password for `ISE Admin`.
8. Request the username and password for `AD User`.
9. Request the username and password for `AD Admin`.
10. Validate the completed credential collection.
11. Make the validated credentials available to operational functions.

Personal credentials are entered manually rather than retrieved from the offline export.

Cancellation of the required input terminates the offline credential retrieval workflow.

### Offline validation

The application validates the structure and required contents of the offline credential collection.

Credential modification information is not required in the same manner as during online retrieval.

Password age reminders based on online credential modification information are therefore not available during offline credential retrieval.

Offline validation does not establish:

- That the exported credentials remain current.
- That the credentials have not been revoked.
- That the export has not been modified.
- That the user retains the same Passbolt resource permissions.
- That target infrastructure systems will accept the credentials.

The user must select an export originating from a trusted source.

### Offline limitations

Offline credential access does not replace:

- Network connectivity to target devices.
- Connectivity to required infrastructure systems.
- Target system authentication.
- Target system authorization.
- Application-level authorization.
- Current operational configuration.
- Applicable information security requirements.

Offline credential access only provides an alternative source of authentication information.

## Credential export

Menu option 101 provides functionality for exporting shared Passbolt resources to a JSON file.

The export supports operational continuity and authorized recovery activities.

Export functionality is restricted through the application's menu authorization mechanism.

Refer to [Menu options](Menu-options).

### Export scope

The export operation processes accessible resources associated with shared Passbolt folders.

The resulting export may contain a broader collection of shared resources than the device credential collection used during ordinary provisioning.

The device credential collection is represented separately within the export to support offline application functionality.

Personal credential resources are not intended to be included in the offline device credential collection.

### Export security

The generated export contains decrypted credential information.

> [!WARNING]
> The credential export is a plaintext JSON file. Its contents are not protected by Passbolt's normal encryption mechanisms once exported.

Anyone who obtains access to the export file may be able to read its contents without authenticating against Passbolt.

The export must therefore be treated as highly sensitive information.

### Export handling

The following principles apply:

- Generate exports only for authorized operational purposes.
- Restrict access to authorized personnel.
- Store exports only in approved and appropriately protected locations.
- Protect exports using approved encryption mechanisms where required.
- Do not include exports in shared application distributions.
- Do not upload exports to GitHub or unauthorized external services.
- Avoid unnecessary duplication.
- Remove obsolete exports in accordance with applicable information security requirements.
- Review export currency following significant credential changes.
- Investigate suspected unauthorized access as an information security incident.

An offline export must not be considered an ordinary application configuration file.

### Export lifecycle

Offline credential exports should be managed throughout their lifecycle.

| Stage | Consideration |
|---|---|
| Creation | Authorized purpose and appropriate export scope. |
| Storage | Confidentiality, access control and protection against unauthorized modification. |
| Maintenance | Currency following credential changes and revocation. |
| Use | Trusted origin and deliberate selection. |
| Replacement | Controlled introduction of a current export. |
| Disposal | Removal in accordance with applicable information security requirements. |

The frequency of export generation and replacement should be determined according to operational continuity and information security requirements.

## Credential lifecycle

Credential management extends beyond initial retrieval and operational use.

The following lifecycle activities should be considered:

| Activity | Responsibility |
|---|---|
| Credential creation | Establish authentication information in the relevant target system. |
| Registration | Maintain the corresponding resource in Passbolt. |
| Authorization | Grant access according to operational requirements. |
| Retrieval | Retrieve credentials through the approved application workflow. |
| Operational use | Use the appropriate credential for the intended operation. |
| Rotation | Change credentials according to applicable requirements. |
| Synchronization | Update Passbolt following changes in target systems. |
| Revocation | Remove access when it is no longer authorized. |
| Recovery | Restore authorized access when required. |
| Disposal | Remove obsolete credential copies and exports. |

Passbolt resource permissions and target system permissions must be maintained independently where applicable.

Revoking access to a Passbolt resource does not necessarily revoke authentication information already retrieved or exported.

## Credential-related error handling

Credential management failures must be handled without unnecessarily exposing sensitive information.

Applicable failure scenarios include:

- Invalid Passbolt configuration.
- Missing private key.
- Unsupported GnuPG version.
- Incorrect private key passphrase.
- TLS certificate validation failure.
- Unexpected server key fingerprint.
- Authentication failure.
- Multi-factor authentication failure.
- Missing required resources.
- Insufficient resource permissions.
- Unsupported resource formats.
- Cryptographic verification failure.
- Duplicate device credential identifiers.
- Invalid credential structures.
- Unavailable or invalid offline export files.
- Invalid target system credentials.

Invalid or incomplete credential collections must not replace a previously established valid collection.

Error messages should provide sufficient information for troubleshooting without exposing passwords, private keys, authentication tokens or decrypted secret contents.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

## Credential-related configuration

Passbolt-specific application configuration is maintained in `settings.json`.

User-specific identity information is maintained separately in `personalsettings.json`.

The following configuration areas are relevant to credential management:

| Configuration area | Purpose |
|---|---|
| Passbolt server | Identification of the intended Passbolt service. |
| Network connectivity | Connection parameters and optional proxy configuration. |
| TLS certificate trust | Verification of the server's HTTPS identity. |
| Server key fingerprint | Verification of the expected OpenPGP server identity. |
| Device credential folder | Identification of the shared provisioning credential collection. |
| User identity | Identification of the individual Passbolt user. |

Configuration changes affecting trust information, credential resource selection or authentication behavior require particular consideration.

Sensitive environment-specific configuration must not be included in unauthorized external distributions.

Refer to [Configuration files](Configuration-files).

## Development and maintenance

The Passbolt integration is implemented through functions using the `pb2_` prefix.

The implementation separates responsibilities associated with:

- Configuration and connectivity verification.
- Identity resolution.
- Cryptographic key handling.
- Authentication.
- Multi-factor authentication.
- API session management.
- Token renewal.
- Resource enumeration.
- Metadata decryption.
- Secret retrieval and decryption.
- Credential collection.
- Credential validation.
- Offline credential loading.
- Session cleanup.

Changes to credential management functionality must consider both information security and compatibility with dependent operational workflows.

### Diagnostic functionality

The application includes diagnostic functionality for validating parts of the Passbolt integration.

This includes testing of:

- Authentication.
- Resource enumeration.
- Resource format compatibility.
- Credential retrieval.
- Authentication token renewal.

Diagnostic functionality should minimize exposure of sensitive information and return non-sensitive status information where practical.

### Testing requirements

Changes affecting credential management should be validated against representative scenarios, including:

- Successful authentication.
- Invalid authentication information.
- Invalid or unavailable private keys.
- Unexpected server identity.
- TLS certificate verification failures.
- Multi-factor authentication.
- Passbolt version 4 and version 5 resource formats.
- Personal and shared resources.
- Missing or duplicate credential identifiers.
- Cryptographic verification failures.
- Authentication token renewal.
- Offline credential retrieval.
- User cancellation.
- Temporary resource cleanup.

Testing must also consider the operational functions that depend on the affected credentials.

Refer to [Testing and validation](Testing-and-validation) and [Development guidelines](Development-guidelines).

## Information security responsibilities

Credential management functionality assists authorized users in accessing authentication information required for operational activities.

It does not replace individual responsibilities associated with:

- Protection of authentication information.
- Protection of private cryptographic keys.
- Appropriate use of privileged accounts.
- Maintenance of current personal credentials.
- Secure handling of offline exports.
- Compliance with applicable authorization requirements.
- Reporting of suspected credential exposure.

Suspected unauthorized access to credentials, private keys or offline exports must be handled according to applicable information security incident management procedures.

Refer to [Information security](Information-security).

## Related documentation

| Page | Description |
|---|---|
| [Installation](Installation) | Passbolt configuration and private key export. |
| [Requirements](Requirements) | Credential management prerequisites. |
| [Architecture](Architecture) | Credential management architecture and design decisions. |
| [Configuration files](Configuration-files) | Application and user-specific configuration. |
| [Integrations](Integrations) | Passbolt and infrastructure system integrations. |
| [Menu options](Menu-options) | Credential export and related operational functionality. |
| [Testing and validation](Testing-and-validation) | Credential management testing requirements. |
| [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) | Authentication and credential-related troubleshooting. |
| [Backup and recovery](Backup-and-recovery) | Operational continuity and recovery considerations. |
| [Information security](Information-security) | Protection of sensitive information. |
| [References](References) | Passbolt, GnuPG and related technical documentation. |

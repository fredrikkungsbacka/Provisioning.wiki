# Credential management

## Overview

The Cisco Provisioning Script uses Passbolt as its centralized credential management platform.

The integration provides authenticated retrieval of personal and shared credentials required for administrative operations against network devices and supporting infrastructure systems.

The application implements Passbolt API communication, OpenPGP authentication, cryptographic verification, multi-factor authentication, resource decryption, credential validation and runtime caching.

Limited offline credential access is available when connectivity to Passbolt cannot be established.

This document is the authoritative documentation source for the application's credential management implementation.

Refer to [Information security](Information-security) for applicable security requirements and risks.

## Credential architecture

Credential management consists of the following components.

| Component | Purpose |
|---|---|
| Passbolt | Centralized credential storage and resource authorization. |
| Passbolt API | Authentication and resource retrieval. |
| OpenPGP | Cryptographic authentication, encryption and signature verification. |
| GnuPG | OpenPGP implementation. |
| `python-gnupg` | Python interface to GnuPG. |
| `requests` | HTTPS communication and API session management. |
| `settings.json` | Shared Passbolt integration configuration. |
| `personalsettings.json` | User-specific identity and application settings. |
| Exported private key | User-specific cryptographic authentication and decryption. |
| Runtime credential cache | Temporary availability of validated credentials. |
| Offline credential export | Alternative source of shared device credentials. |

Credentials must not be embedded in the Python source code or ordinary application configuration files.

## Prerequisites

Online credential retrieval requires:

- Access to the configured Passbolt server.
- A valid Passbolt account.
- An exported OpenPGP private key.
- The corresponding private key passphrase.
- Access to required personal and shared resources.
- Multi-factor authentication where required.
- A functional GnuPG installation.
- Valid TLS and cryptographic trust configuration.

Refer to [Installation](Installation) for workstation preparation and private key export instructions.

## Personal credentials

The application requires four personal Passbolt resources.

These resources must be created within the user's private workspace.

| Resource name | Purpose | Runtime identifier |
|---|---|---|
| `AD User` | Standard Active Directory authentication. | `ad_user` |
| `AD Admin` | Privileged Active Directory authentication. | `ad_admin` |
| `ISE User` | Standard Cisco ISE authentication. | `ise_user` |
| `ISE Admin` | Privileged Cisco ISE authentication. | `ise_admin` |

Resource names must match the expected names exactly.

Each personal resource must contain a valid username and password.

The application identifies personal resources using both their names and personal resource attributes. A shared resource with an equivalent name must not be considered a replacement for a required personal resource.

Standard and privileged credentials are maintained separately to support least privilege and separation of administrative identities.

### Password maintenance

When an Active Directory or Cisco ISE password is changed, the corresponding Passbolt resource must be updated.

The application uses available credential modification information to provide password maintenance reminders.

These reminders do not independently establish the actual password age or validity within the target system.

Changing a password stored in a Passbolt resource does not require exporting the user's OpenPGP private key again.

Changes to the Passbolt private key or its protection may require a new key export.

## Shared device credentials

Shared device credentials are maintained in a designated Passbolt folder.

The folder is identified through the `folder_id` property in the `passbolt` section of `settings.json`.

The application uses the configured folder identifier rather than relying exclusively on the folder's display name.

### Resource identification

The resource description is used as the application-specific identifier for shared device credentials.

The identifier is obtained from the decrypted secret description where available, otherwise from the resource metadata.

Device credential identifiers must be unique within the configured credential collection.

Resources without a required description identifier or with duplicate identifiers are rejected.

### Credential formats

Shared device credentials may contain either a username and password or a password without an associated username.

| Credential format | Typical purpose |
|---|---|
| Username and password | Authentication requiring an explicit account identity. |
| Password only | Shared secrets or authentication mechanisms without an associated username. |

The application normalizes these formats into the runtime credential structure expected by operational functions.

Password-only resources must not be assigned arbitrary usernames solely to satisfy a configuration convention.

## User identity management

Passbolt identifies users through UUIDs.

The application resolves the Passbolt user identity during authentication and retains relevant identity information in `personalsettings.json`.

This reduces the need for users to manually retrieve and configure their Passbolt UUID.

Persisted identity information is distinct from authentication credentials and does not independently establish successful authentication.

Changes to the Passbolt account or private key may require identity information to be resolved again.

## Private key management

The application requires access to the user's exported OpenPGP private key.

The private key is used for cryptographic authentication and decryption of credential information.

The corresponding passphrase is requested during authentication.

The private key must remain associated with the intended Passbolt user identity.

### Temporary GnuPG environment

The application creates an isolated temporary GnuPG environment for Passbolt operations.

This avoids unnecessary dependencies on the user's ordinary GnuPG keyring.

Relevant cryptographic keys are imported into the temporary environment as required.

The GnuPG configuration disables automatic key retrieval and automatic key import. Required keys are instead obtained through the application's controlled Passbolt workflow.

The temporary environment is cleaned up when the authentication and resource retrieval workflow finishes.

Temporary file cleanup must not be interpreted as guaranteed secure erasure of cryptographic material.

## Online authentication

The application implements the Passbolt OpenPGP-based JWT authentication workflow.

### Authentication sequence

The authentication process includes:

1. Verify connectivity and TLS trust.
2. Initialize the HTTPS session.
3. Initialize the temporary GnuPG environment.
4. Import the user's private key.
5. Resolve the Passbolt user identity.
6. Retrieve and verify the Passbolt server's public key.
7. Generate and encrypt the authentication challenge.
8. Submit the authentication request.
9. Decrypt and validate the authentication response.
10. Establish the authenticated JWT session.
11. Complete multi-factor authentication where required.
12. Save validated user identity information.
13. Retrieve required credential resources.

Authentication must complete successfully before credential resources are accepted.

### TLS verification

The application requires TLS certificate verification for normal Passbolt integration.

The `verifycert` setting must be enabled.

The configured certificate authority information is used when establishing trust in the HTTPS connection.

TLS verification and OpenPGP verification serve different purposes and must not be considered interchangeable.

| Verification | Purpose |
|---|---|
| TLS certificate verification | Establish trust in the HTTPS connection. |
| Server OpenPGP fingerprint verification | Establish trust in the Passbolt cryptographic identity. |
| Authentication challenge verification | Associate the authentication response with the initiated request. |
| Resource signature verification | Verify the expected cryptographic signer of retrieved information. |

### Multi-factor authentication

The application supports time-based one-time password authentication (TOTP).

When Passbolt indicates that TOTP authentication is required, the application requests an OTP from the user.

The passphrase and OTP are entered through masked input dialogs.

Authentication prompts permit a limited number of attempts.

Cancellation or unsuccessful authentication terminates the credential retrieval workflow.

Support for TOTP must not be interpreted as support for every multi-factor authentication provider available in Passbolt.

## Session and token management

Authenticated API communication uses JSON Web Tokens (JWTs).

The application manages access and refresh tokens within the authentication workflow.

The access token is used for authenticated API requests. The refresh token supports renewal of the authenticated session when required.

Authentication-related state is maintained separately from the validated runtime credential collection.

Completion of Passbolt resource retrieval does not require an authenticated Passbolt API session to remain active throughout subsequent device operations.

Authentication state and temporary cryptographic resources are cleaned up through the integration's completion functions.

Tokens and authentication-related values must not be included in diagnostic output.

## Passbolt API compatibility

The application supports relevant resource formats used by Passbolt API v4 and v5.

Support is based on the implemented authentication, resource and metadata formats rather than a general assumption of compatibility with every Passbolt API endpoint.

### Resource format differences

| Area | Traditional resource formats | Encrypted metadata formats |
|---|---|---|
| Resource name | Available through resource metadata. | May require metadata decryption. |
| Username | Available through resource metadata. | May require metadata decryption. |
| Description | Metadata or encrypted secret. | May require metadata or secret decryption. |
| Password | Encrypted secret. | Encrypted secret. |
| Metadata keys | Not required for unencrypted metadata. | User-specific or shared metadata keys. |

The application handles resources according to their actual structure.

This allows supported traditional and encrypted metadata resources to coexist within the same Passbolt environment.

### Encrypted metadata

Encrypted metadata is decrypted using the applicable user-specific or shared metadata key.

The application validates the decrypted metadata structure, including the expected object type and resource type identifier.

Only recognized descriptive properties are merged into the resource representation.

Decrypted metadata must not overwrite authoritative server-provided properties such as:

- Resource identifiers.
- Folder identifiers.
- Resource permissions.
- Author identifiers.
- Modification timestamps.
- Encrypted secret information.

This separation prevents descriptive metadata from replacing information used for resource identification and authorization-related processing.

### Secret formats

The application supports applicable password-string and structured JSON secret formats.

Password-string resources are normalized into a password property.

Structured secrets are decoded and validated as JSON objects.

For resources using encrypted v5 metadata, the expected structured secret object type is `PASSBOLT_SECRET_DATA`.

Unsupported or invalid secret formats are rejected.

## Cryptographic resource verification

Successful decryption alone does not establish that retrieved credential information originates from an expected signer.

The application performs additional verification of encrypted metadata and resource secrets.

### Resource identity verification

Retrieved secrets are checked against the expected resource identifier and authenticated user identifier.

Unexpected identifiers result in unsuccessful credential retrieval.

### Signature verification

The application determines the expected signer based on the resource type and available author information.

Personal resource secrets are associated with the user's cryptographic identity.

For shared resource secrets, the application uses the available secret author information or resource modifier information to identify the expected signing key.

Required peer public keys are retrieved through the Passbolt integration.

Shared metadata may be signed using the shared metadata key or an applicable author key.

Decrypted information is accepted only when the implemented cryptographic verification requirements are satisfied.

Unexpected signing identities, missing required keys and invalid signatures must not be resolved by disabling verification.

## Resource retrieval

The application retrieves only the resource collections required for the selected credential management workflow.

Normal provisioning credential retrieval differs from the broader shared-folder export operation.

### Normal retrieval

The application:

1. Establishes an authenticated Passbolt session.
2. Retrieves the available resource inventory.
3. Identifies resources associated with the configured device credential folder.
4. Identifies the required personal resources.
5. Filters unrelated resources where possible.
6. Decrypts and validates applicable metadata.
7. Retrieves and decrypts required secrets.
8. Verifies resource identities and signatures.
9. Normalizes personal and shared credentials.
10. Validates the completed credential collection.

Unrelated personal resources with unreadable encrypted metadata may be skipped.

However, unreadable metadata must not result in acceptance of an incomplete required credential collection.

Failures affecting required device resources terminate retrieval.

### Credential validation

Before the credential collection becomes available to operational functions, the application validates its structure and required contents.

Validation includes applicable checks for:

- Required personal credential identifiers.
- Valid personal usernames and passwords.
- Required shared device credential structures.
- Supported credential data types.
- Nonempty required values.
- Unexpected control characters.
- Required online credential modification information.

Credential structure validation does not establish that the target systems will accept the retrieved credentials.

Target system authentication remains an independent verification step.

## Runtime credential caching

Validated credentials are retained in the application's runtime credential collection.

The global `secret` dictionary provides access to these credentials for operational functions.

The `pb2_ensure_secrets()` function checks whether a successful credential collection is already available before initiating a new retrieval workflow.

The runtime collection is updated only after successful validation.

This avoids repeated Passbolt authentication during subsequent operations within the same script execution.

### Cache limitations

Credentials retained in memory may become outdated during a long-running application session.

Changes to passwords or Passbolt resource permissions do not necessarily invalidate credentials already retrieved by the application.

Restarting the script allows a new credential collection to be retrieved when required.

Runtime caching is not persistent credential storage and does not provide guaranteed secure memory erasure.

Refer to [Information security](Information-security).

## Offline credential access

Offline credential access provides limited operational continuity when connectivity to Passbolt cannot be established.

It is a controlled fallback rather than an alternative to normal credential management.

### Activation

The application verifies connectivity to the configured Passbolt server with TLS verification enabled.

If the connectivity check fails, the user is informed of the failure and asked whether a trusted local offline export should be used.

The application does not automatically import offline credential data.

Authentication failures during an otherwise available online Passbolt workflow do not automatically initiate offline retrieval.

TLS verification must not be disabled to enable offline access.

### Offline workflow

1. Detect unsuccessful Passbolt connectivity verification.
2. Inform the user of the connectivity or TLS failure.
3. Request explicit confirmation to use a trusted offline export.
4. Allow the user to select a JSON export file.
5. Read and validate the exported device credentials.
6. Request the `ISE User` username and password.
7. Request the `ISE Admin` username and password.
8. Request the `AD User` username and password.
9. Request the `AD Admin` username and password.
10. Validate the completed credential collection.
11. Update the runtime credential cache.

Personal credentials are entered manually rather than retrieved from the offline export.

Passwords are entered through masked input dialogs.

Cancellation of required input terminates the offline workflow.

### Offline file structure

The offline loader requires a successful export status and a valid `device` credential collection.

The following example illustrates the minimum relevant structure using fictional values:

```json
{
  "status": "success",
  "device": {
    "example-account": {
      "username": "example-user",
      "password": "example-password"
    },
    "example-shared-secret": {
      "username": null,
      "password": "example-secret"
    }
  }
}
```

The complete export may contain additional shared resource information.

The offline loader reads the device credential collection and converts it into the runtime format.

### Offline validation

The offline workflow validates the required credential structure without requiring online modification timestamps.

Password age reminders based on online resource modification information are therefore unavailable during offline retrieval.

Offline validation does not establish:

- Credential freshness.
- Current Passbolt resource permissions.
- Cryptographic authenticity of the export.
- Whether the export has been modified.
- Whether the credentials remain valid in target systems.

Only trusted and appropriately protected exports should be used.

Offline access does not bypass target system authentication, authorization or application-level permission requirements.

## Credential export

Menu option 101 provides functionality for exporting shared Passbolt resources to a JSON file.

Refer to [Menu options](Menu-options).

### Export scope

The export operation processes accessible resources associated with shared Passbolt folders.

Its scope is broader than the configured device credential folder used during normal provisioning.

The export includes a separate device credential collection to support offline application functionality.

Personal resources are not part of the intended shared-folder export scope.

### Export workflow

1. Initiate the authorized export operation.
2. Authenticate against Passbolt.
3. Complete required multi-factor authentication.
4. Retrieve the shared folder and resource inventory.
5. Identify resources within the export scope.
6. Decrypt and verify applicable metadata and secrets.
7. Prepare the shared resource collection.
8. Prepare the separate device credential collection.
9. Write the resulting JSON export to the selected location.

The export preserves the existing plaintext export format for compatibility with the offline credential loader.

### Export protection

> [!WARNING]
> The export contains decrypted authentication information in plaintext JSON format and may include shared resources beyond those required for device provisioning.

The export does not independently provide cryptographic authenticity, integrity verification or encryption.

Export files must be protected according to [Information security](Information-security).

An offline export is not a complete Passbolt platform backup.

Refer to [Backup and recovery](Backup-and-recovery) for operational continuity and credential recovery considerations.

## Implementation reference

The Passbolt integration is implemented through functions using the `pb2_` prefix.

The following table identifies selected functions relevant to maintenance and troubleshooting.

| Function | Responsibility |
|---|---|
| `pb2_login()` | Initialize cryptographic authentication and establish the Passbolt session. |
| `pb2_prompt_login()` | Manage interactive passphrase and OTP prompts. |
| `pb2_mfa()` | Complete applicable multi-factor authentication. |
| `pb2_save_identity()` | Persist validated user identity information. |
| `pb2_peer_key()` | Retrieve applicable peer public keys. |
| `pb2_get_metadata_private_key()` | Retrieve and prepare shared metadata keys. |
| `pb2_decrypt()` | Perform decryption and applicable signature verification. |
| `pb2_decrypt_metadata()` | Decrypt and validate encrypted resource metadata. |
| `pb2_resource_secret()` | Retrieve and verify an individual resource secret. |
| `pb2_collect()` | Perform common resource traversal and credential collection. |
| `pb2_get_secrets()` | Retrieve credentials for normal application operations. |
| `pb2_validate_secrets()` | Validate the completed runtime credential structure. |
| `pb2_ensure_secrets()` | Ensure that validated operational credentials are available. |
| `pb2_export()` | Prepare the shared-folder credential export. |
| `pb2_load_offline()` | Load offline device credentials and request personal credentials. |
| `pb2_finish()` | Complete the integration workflow and perform cleanup. |
| `pb2_test()` | Test authentication and resource retrieval. |

The Python source code remains authoritative for function signatures and implementation behavior.

## Configuration management

Passbolt integration settings are maintained in the `passbolt` section of `settings.json`.

Relevant configuration includes:

| Property | Purpose |
|---|---|
| `URL` | Passbolt server location. |
| `port` | HTTPS service port. |
| `verifycert` | TLS certificate verification requirement. |
| `cafile` | Certificate authority trust information. |
| `folder_id` | Shared device credential folder identifier. |

Additional configuration may be required for cryptographic trust, proxy communication and other integration-specific behavior.

User-specific identity information is maintained separately in `personalsettings.json`.

Private keys, passwords, passphrases, OTP values and authentication tokens must not be embedded in ordinary configuration files.

Refer to [Configuration files](Configuration-files).

## Error handling

Credential retrieval must not proceed using an incomplete or invalid credential collection.

| Failure | Expected behavior |
|---|---|
| TLS verification disabled | Reject normal credential retrieval. |
| Passbolt connectivity check unsuccessful | Offer explicit offline retrieval. |
| Invalid private key or passphrase | Reject authentication. |
| Unsuccessful MFA | Terminate authentication after permitted attempts. |
| Unexpected cryptographic identity | Reject affected authentication or resource retrieval. |
| Invalid required resource metadata | Reject affected required credential retrieval. |
| Missing personal resource | Reject incomplete credential collection. |
| Duplicate device identifier | Reject the credential collection. |
| Invalid offline export | Reject offline credential retrieval. |
| User cancellation | Terminate the affected workflow. |
| Invalid completed credential collection | Do not update the runtime credential cache. |

Error messages should provide sufficient information for troubleshooting without exposing authentication secrets or cryptographic material.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

## Development and validation

The Passbolt integration provides dedicated functionality for authentication and resource retrieval testing.

The `pb2_test()` function supports two testing levels:

| Test | Scope |
|---|---|
| Authentication and resource listing | Verify authentication and resource inventory access without retrieving resource passwords. |
| Extended credential retrieval | Retrieve and decrypt required credentials into memory for validation. |

The test returns non-sensitive status information and resource counts rather than decrypted passwords.

The test does not populate the normal operational credential cache.

JWT refresh functionality should also be validated when changes affect authentication or session management.

Changes to the Passbolt integration should be tested against representative traditional and encrypted metadata resource formats.

Particular attention should be given to cryptographic verification, required resource identification, authentication failures, cancellation, offline compatibility and cleanup behavior.

Refer to [Testing and validation](Testing-and-validation).

## Known limitations

The following limitations are particularly relevant to credential management.

| Limitation | Operational consequence |
|---|---|
| Runtime credential caching | Retrieved credentials may become outdated during execution. |
| Plaintext offline exports | Exported credentials require independent storage protection. |
| Offline structure validation | Export authenticity and credential freshness are not independently verified. |
| Shared-folder export scope | Exports may contain more credentials than required for provisioning. |
| TOTP-specific MFA support | Other MFA providers may require additional implementation. |
| API and resource format dependencies | Passbolt changes may require application updates. |
| Temporary file and memory cleanup | Guaranteed secure erasure is not provided. |
| Target system independence | Successful Passbolt retrieval does not establish successful target system authentication. |

These limitations should be considered when modifying the integration or evaluating future improvements.

Refer to [Information security](Information-security) for associated security risks and design decisions.

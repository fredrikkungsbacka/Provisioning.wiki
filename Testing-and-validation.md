# Testing and validation

## Overview

Testing and validation ensure that application changes behave as intended without introducing unintended operational or security consequences.

The application interacts with network devices, infrastructure APIs, authentication systems and the SecureCRT scripting environment.

Testing therefore requires a combination of static analysis, functional verification and practical validation against representative infrastructure.

The extent of testing should reflect the operational impact of the change rather than the number of source code lines modified.

## Testing principles

The following principles apply to application development and maintenance:

- Static analysis complements but does not replace functional testing.
- Successful command execution does not necessarily establish a successful operational outcome.
- Configuration changes should be verified against the actual state of affected systems.
- Changes to shared functions require consideration of dependent functionality.
- Expected failures and user cancellation should be tested alongside successful execution.
- Destructive operations require appropriate recovery capabilities.
- Testing should be proportionate to operational risk.
- Known limitations and unresolved findings should be documented.

## Testing methods

| Method | Purpose |
|---|---|
| Static analysis | Identify programming errors, type inconsistencies, code quality issues and common security weaknesses. |
| Unit testing | Verify isolated functions and data processing. |
| Functional testing | Verify individual application operations. |
| Integration testing | Verify interaction with external infrastructure systems. |
| Regression testing | Verify that existing functionality remains operational following changes. |
| Compatibility testing | Verify behavior across representative software and hardware environments. |
| Negative testing | Verify behavior when invalid input or unexpected conditions occur. |
| Security testing | Verify security-related functionality and protection of sensitive information. |
| End-to-end testing | Verify complete operational workflows across affected systems. |

Not every change requires every testing method.

## Static analysis

The following tools are used during application development.

| Tool | Purpose |
|---|---|
| Pylint | Code quality, coding conventions and potential programming errors. |
| Mypy | Static type checking and validation of type annotations. |
| Bandit | Identification of common security issues in Python source code. |

Static analysis should be performed before functional validation of significant code changes.

Identified findings should be corrected or evaluated and justified.

Intentional architectural decisions, SecureCRT runtime dependencies and established operational workarounds must be considered when evaluating findings.

A successful static analysis result does not establish that the application will behave correctly during actual execution.

Refer to [Development guidelines](Development-guidelines) for tool usage, coding conventions and handling of findings.

## Unit testing

Automated unit testing may complement existing development and validation practices.

Functions that do not depend directly on SecureCRT or external infrastructure are particularly suitable for isolated testing.

Examples include:

- IP address and network calculations.
- MAC address normalization.
- Hostname and interface validation.
- Regular expression processing.
- Configuration data processing.
- Software version comparison.
- API response interpretation.
- Credential structure validation.

Representative test data and mock objects may be used to simulate external dependencies.

The application's single-file architecture and SecureCRT runtime dependencies must be considered when introducing automated testing.

Application architecture should not be unnecessarily modified solely to accommodate a testing framework.

Mock-based testing does not replace practical validation against actual network devices and infrastructure systems.

## SecureCRT testing

SecureCRT is the application's execution environment and provides functionality that cannot be fully validated through ordinary Python static analysis.

Changes affecting SecureCRT interaction must be tested within the actual scripting environment.

### Terminal communication

Particular attention should be given to changes involving:

- `Screen.Send()`
- `Screen.WaitForString()`
- `Screen.ReadString()`
- `Sleep()`
- Prompt detection.
- Command echo handling.
- Terminal synchronization.
- Session and tab management.

Terminal communication depends on device response times, connection characteristics and network operating system behavior.

Established delays and synchronization mechanisms must not be removed solely because they appear unnecessary during code review.

Changes to terminal communication should be tested against representative devices using applicable serial console and SSH connections.

### User interface

Changes affecting interactive dialogs should verify:

- Correct menu presentation.
- Button and keyboard interaction.
- Input validation.
- Confirmation dialogs.
- Password masking.
- Cancellation behavior.
- Error messages.
- Dialog closure and return values.

Both interactive menu execution and direct execution through the SecureCRT Button Bar should be considered where applicable.

## Functional testing

Functional testing verifies that an individual application operation produces its intended result.

Testing should include applicable initialization, input validation, authentication, execution, error handling and cleanup.

### Device provisioning

Device provisioning is a multi-system operation and requires end-to-end validation.

| Area | Expected verification |
|---|---|
| Device identification | Correct model and hardware characteristics are identified. |
| Initial device state | Required provisioning prerequisites are fulfilled. |
| Firmware | Intended software version is installed and running. |
| Interface configuration | Correct access and trunk interfaces are configured. |
| Management configuration | Intended management connectivity is established. |
| IP address management | Correct address allocation is recorded. |
| Infrastructure registration | Required device records are created in applicable systems. |
| DNS | Required DNS records are available and correct. |
| Configuration persistence | Required configuration survives a reload. |
| Logging | Relevant operational information is available. |

The resulting device configuration and infrastructure records should be verified independently of the application's reported result.

### Device management

Device registration, removal, renaming, firmware upgrades and monitoring operations should be validated against all affected systems.

Verify that the intended objects are modified and that unrelated objects remain unaffected.

### Interface and VLAN configuration

Testing should verify:

- Correct target device and interface.
- Valid interface and VLAN identifiers.
- Expected standardized configuration.
- Handling of existing configuration.
- Applicable model-specific behavior.
- Configuration persistence.
- Expected connectivity and authentication behavior.

Where applicable, compare the resulting configuration against the intended standardized configuration.

### Endpoint management

Endpoint-related testing should verify MAC address normalization, endpoint identification, creation, modification and group assignment.

Both existing and previously unknown endpoints should be considered.

Where an operation accepts multiple MAC addresses, verify handling of valid, invalid and duplicate entries.

### Bulk operations

Bulk operations require particular consideration because incorrect behavior may affect multiple devices.

Testing should include:

- Validation of target device lists.
- Validation of command input.
- Successful execution against a limited representative device set.
- Unreachable or incompatible devices.
- Partial execution.
- Identification of successful and unsuccessful targets.
- Operational recovery considerations.

Configuration-changing bulk operations should be validated against a limited and controlled device set before broader execution.

### Certificate management

Certificate-related operations should verify:

- Correct certificate signing request contents.
- Expected subject and subject alternative names where applicable.
- Required cryptographic parameters.
- Correspondence between certificates and private keys.
- Correct certificate package contents.
- Protection of generated private keys.
- Handling of invalid input and unsuccessful file operations.

Generated certificate material should be independently inspected where practical.

## Integration testing

Infrastructure integrations must be validated against representative deployed systems.

Testing should consider both the application response and the actual state of the external system.

| Test area | Expected verification |
|---|---|
| Connectivity | The intended service can be reached. |
| Authentication | Valid credentials establish the required access. |
| Authorization | The account has appropriate permissions for the operation. |
| Request construction | Requests contain the intended parameters and identifiers. |
| Response processing | Expected responses are interpreted correctly. |
| Error handling | Unexpected responses and unsuccessful requests are handled appropriately. |
| Write operations | Intended changes are present in the target system. |
| Resource cleanup | Temporary resources and sessions are handled appropriately. |

Changes to shared API functions should be tested against representative dependent operations.

Refer to [Integrations](Integrations) for the application integration inventory.

### Partial execution

Operations involving multiple independent infrastructure systems may complete only partially.

Testing should consider scenarios where an earlier activity succeeds but a subsequent activity fails.

For example, device provisioning may successfully allocate an IP address and configure the device before registration in another infrastructure system fails.

The application must not incorrectly report complete success.

Available operational feedback should support identification of completed, incomplete and uncertain activities.

Refer to [Backup and recovery](Backup-and-recovery) for operational recovery procedures.

## Credential management testing

Changes affecting the Passbolt integration require validation of authentication, resource retrieval, cryptographic verification and runtime credential handling.

### Online credential retrieval

| Test scenario | Expected result |
|---|---|
| Valid authentication | Required credentials are retrieved and validated. |
| Invalid private key | Authentication is rejected. |
| Incorrect passphrase | Authentication fails without exposing sensitive information. |
| MFA required | The applicable TOTP authentication workflow is initiated. |
| Invalid OTP | Authentication does not proceed without successful MFA. |
| Invalid TLS trust | Online credential retrieval does not proceed. |
| Unexpected server fingerprint | Cryptographic authentication is rejected. |
| Invalid resource signature | Affected credential information is rejected. |
| Missing required personal resource | The incomplete credential collection is rejected. |
| Duplicate device identifier | The invalid credential collection is rejected. |
| Supported v4 and v5 resource formats | Required metadata and secrets are processed correctly. |
| JWT refresh | Authenticated session renewal functions correctly. |
| User cancellation | The affected workflow terminates appropriately. |
| Successful credential validation | The operational credential cache is updated. |
| Unsuccessful credential validation | Invalid credentials do not replace the operational cache. |

### Offline credential retrieval

| Test scenario | Expected result |
|---|---|
| Passbolt connectivity check fails | Explicit offline retrieval is offered. |
| Online authentication fails | Offline retrieval is not initiated automatically. |
| Valid offline export | Device credentials are loaded and personal credentials are requested. |
| Invalid JSON | The export is rejected. |
| Missing required device data | The incomplete credential collection is rejected. |
| Invalid personal credentials structure | Validation fails. |
| User cancellation | Offline retrieval terminates. |
| Successful offline validation | The completed credential collection becomes available. |

Offline tests must use appropriately protected test exports.

Structural validation must not be interpreted as verification of credential freshness or cryptographic authenticity.

### Dedicated integration testing

The `pb2_test()` function provides dedicated Passbolt integration testing.

It supports authentication and resource listing, with optional extended credential retrieval.

The function can assist in isolating Passbolt integration issues from ordinary device operations.

Changes affecting authentication or resource processing should also be validated through representative operational workflows.

Refer to [Credential management](Credential-management) for implementation details and known limitations.

## Authorization testing

Application-level authorization should be verified independently of target system authentication.

Testing should include:

- Users with the required menu permissions.
- Users without the required menu permissions.
- Interactive menu execution.
- Direct execution using script arguments.
- Hidden menu options.
- Operations requiring privileged credentials.

Menu visibility must not be considered equivalent to authorization.

Target system and credential resource permissions must remain independently enforced.

Refer to [Information security](Information-security).

## Configuration and dependency testing

Changes affecting application configuration should verify:

- Required file availability.
- Valid JSON syntax.
- Required configuration properties.
- Expected data types.
- Compatibility with existing user-specific settings.
- Appropriate handling of missing or invalid values.
- Compatibility between source code and shared configuration files.

Changes affecting Python dependencies should verify application startup, affected package functionality and relevant regression scenarios.

Automatic dependency maintenance may change the execution environment independently of an application release.

Refer to [Configuration files](Configuration-files) and [Release management](Release-management).

## Regression testing

Regression testing verifies that existing functionality remains operational after changes.

Changes to shared functions require particular attention because they may affect multiple otherwise unrelated menu operations.

The following areas provide a practical regression testing baseline.

| Area | Verification |
|---|---|
| Application startup | Initialization and prerequisite checks complete successfully. |
| Main menu | Available operations are presented correctly. |
| Direct execution | Authorized operations can be initiated through script arguments. |
| Credential retrieval | Required personal and shared credentials remain available. |
| Device identification | Representative device models are identified correctly. |
| Terminal communication | Commands and responses are processed correctly. |
| Interface configuration | Representative standardized configuration remains correct. |
| Infrastructure integrations | Representative API operations remain functional. |
| Error handling | Expected failures are handled predictably. |
| Session management | Sessions and tabs remain in an appropriate state. |

Additional regression scenarios should be selected according to the affected functionality.

For example, a change to `crt_sendline()` may require testing several device operations, while a change to an isolated input validation function may require a more limited test scope.

Previously corrected defects should be considered when selecting regression scenarios.

## Compatibility testing

Testing should consider representative combinations of the components affected by a change.

| Component | Compatibility considerations |
|---|---|
| Windows | Local execution environment. |
| SecureCRT | Python scripting and terminal behavior. |
| Python | Language features and runtime behavior. |
| Python packages | Package interfaces and dependencies. |
| GnuPG | Passbolt authentication and cryptographic operations. |
| Cisco devices | Hardware capabilities and model definitions. |
| Cisco IOS and IOS XE | CLI behavior and firmware management. |
| Connection types | Serial console and SSH. |
| Infrastructure systems | API behavior and authentication. |
| Configuration files | Structures, properties and data types. |

Testing every possible combination is not necessarily practical.

Representative combinations should be selected based on operational usage, known compatibility differences and the potential impact of the change.

Refer to [Requirements](Requirements) and [Supported devices](Supported-devices).

## Negative testing

Negative testing verifies application behavior when expected conditions are not fulfilled.

| Test condition | Expected behavior |
|---|---|
| Invalid user input | Reject inappropriate input before configuration changes are initiated. |
| User cancellation | Terminate the affected workflow appropriately. |
| Missing configuration file | Identify the missing prerequisite. |
| Invalid configuration data | Reject or report the affected configuration. |
| Unknown device model | Prevent unsupported model-dependent operations. |
| Unreachable device | Handle the connectivity failure appropriately. |
| Invalid credentials | Report authentication failure without exposing credentials. |
| Insufficient permissions | Prevent unauthorized execution. |
| Unexpected API response | Do not process invalid responses as valid data. |
| Connection timeout | Terminate or recover within an appropriate time. |
| Unexpected terminal output | Do not incorrectly report successful execution. |
| Partial execution | Provide information supporting operational recovery. |

Negative testing should be performed without introducing unnecessary operational disruption or account lockouts.

## Security testing

Security-related changes should be evaluated through both static analysis and functional testing.

Particular attention should be given to:

- Authentication and authorization.
- Separation of standard and privileged accounts.
- TLS and cryptographic verification.
- Input validation and command construction.
- Handling of credentials and private keys.
- Logging and diagnostic output.
- Temporary file handling.
- Offline credential processing.
- Behavior when security-related prerequisites are not fulfilled.

Production credentials and sensitive infrastructure information should not be used in test data unless necessary and appropriately protected.

Static security analysis does not independently establish that the application is free from vulnerabilities.

Refer to [Information security](Information-security).

## Risk-based testing

The extent of testing should reflect the potential operational consequences of incorrect behavior.

| Change impact | Examples | Recommended validation |
|---|---|---|
| Low | Documentation, comments and minor presentation changes. | Review and applicable static analysis. |
| Moderate | Input validation, isolated utility functions and read-only operations. | Static analysis and targeted functional testing. |
| High | Shared functions, authentication, API write operations and device configuration. | Static analysis, functional testing and relevant regression testing. |
| Critical | Factory default, firmware management, bulk configuration and multi-system operations. | Comprehensive functional validation and verified recovery capabilities. |

These classifications provide guidance rather than a separate formal approval process.

A small source code change may require extensive testing when it affects widely used functionality.

## Test environments

Testing should preferably use non-production infrastructure or an environment specifically approved for testing.

Representative test environments may include:

- Supported network devices.
- Serial console and SSH connectivity.
- Representative software versions.
- Appropriate test accounts.
- Representative configuration files.
- Test objects in supporting infrastructure systems.

Where dedicated test infrastructure is unavailable, production testing must be appropriately controlled.

The potential operational impact, affected systems, required authorization and recovery capabilities must be considered before execution.

Production infrastructure must not be used for uncontrolled experimentation.

#### JWT refresh validation

The application provides a dedicated JWT refresh test through `pb2_test_refresh()`.

The test waits for the original access token to expire, performs an authenticated read operation and verifies that both tokens have been renewed without changing the authenticated user identity.

The test requires user confirmation before waiting and limits the waiting period to 15 minutes.

## Test documentation

Significant test activities should be documented sufficiently to support troubleshooting, knowledge transfer and future regression testing.

Documentation should be proportionate to the scope of the change.

A practical test record may contain:

| Field | Description |
|---|---|
| Application version | Version or Git revision being tested. |
| Test date and tester | When and by whom the test was performed. |
| Functionality | Affected function or menu operation. |
| Environment | Relevant device, software and connection characteristics. |
| Test scenario | Behavior being verified. |
| Expected result | Intended outcome. |
| Actual result | Observed outcome. |
| Status | Passed, Failed, Blocked or Not tested. |
| Remarks | Relevant findings, limitations or follow-up actions. |

Sensitive diagnostic information must be sanitized before inclusion in externally accessible documentation or repositories.

Routine development changes do not necessarily require separate formal test records.

Significant compatibility changes, security-related changes and corrected operational defects benefit from retained validation information.

## Validation checklist

The following checklist should be adapted to the scope and operational impact of the change.

- [ ] Applicable Pylint, Mypy and Bandit analysis completed.
- [ ] Identified static analysis findings resolved or justified.
- [ ] Modified functionality tested in the appropriate execution environment.
- [ ] Expected operational outcome independently verified where applicable.
- [ ] Relevant error and cancellation scenarios tested.
- [ ] Dependent functionality considered.
- [ ] Required regression testing completed.
- [ ] Applicable compatibility and security considerations evaluated.
- [ ] Recovery capabilities verified for high-impact operations.
- [ ] Outstanding findings and limitations documented.

Release preparation and distribution are described in [Release management](Release-management).

## Continuous improvement

Operational defects, compatibility issues, unsuccessful operations and user feedback should be used to improve future testing.

Where practical, corrected defects should be converted into repeatable regression scenarios.

Testing practices should evolve with the application without introducing unnecessary administrative or architectural complexity.

The objective is reliable operational behavior rather than compliance with a particular testing framework.
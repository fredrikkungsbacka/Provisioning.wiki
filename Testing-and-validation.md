# Testing and validation

## Overview

Testing and validation are essential to ensuring the operational reliability, security and compatibility of the Cisco Provisioning Script.

The application performs operations that may directly affect production network devices and supporting infrastructure systems.

Successful execution of Python code does not necessarily establish that an operational workflow functions correctly or that the intended infrastructure changes have been applied.

Testing must therefore consider both application behavior and the actual outcome of operational changes.

## Testing objectives

The primary objectives of testing are to:

- Verify that new functionality operates as intended.
- Ensure that existing functionality remains unaffected by changes.
- Identify programming errors and security issues.
- Verify compatibility with supported network devices.
- Verify compatibility with supporting infrastructure systems.
- Validate error handling and recovery behavior.
- Prevent unintended configuration changes.
- Minimize operational risks associated with new releases.
- Preserve established compatibility mechanisms and operational workarounds.

Testing should be proportionate to the complexity, scope and potential operational impact of the change.

## Testing principles

The following principles apply:

- Test changes in an environment representative of the intended operational environment.
- Verify actual operational outcomes rather than relying solely on application messages.
- Include both successful execution and expected failure scenarios.
- Consider dependencies between functions and infrastructure systems.
- Preserve established operational behavior unless changes are intentional.
- Use representative network device models and connection types.
- Document significant test results and identified limitations.
- Protect sensitive information used or generated during testing.

Successful static code analysis must not be considered sufficient evidence of operational correctness.

## Testing categories

| Category | Purpose |
|---|---|
| Static analysis | Identify programming errors, type inconsistencies and potential security issues. |
| Unit testing | Verify isolated functions and individual components. |
| Functional testing | Verify that individual operations behave as intended. |
| Integration testing | Verify communication with supporting infrastructure systems. |
| Regression testing | Verify that existing functionality remains unaffected by changes. |
| Compatibility testing | Verify functionality across supported devices, software and execution environments. |
| Negative testing | Verify behavior when invalid input or expected failures occur. |
| Security testing | Verify security-related behavior and protection of sensitive information. |
| End-to-end testing | Verify complete operational workflows across affected systems. |

The applicable testing categories should be determined by the nature and operational impact of the change.

## Static analysis

Static analysis should be performed before functional testing and release.

The following tools are used:

| Tool | Purpose |
|---|---|
| Pylint | Code quality, coding conventions and potential programming errors. |
| Mypy | Static type checking and validation of type annotations. |
| Bandit | Identification of common security issues in Python source code. |

Static analysis can be performed using:

```cmd
python -m pylint provisioning.py
python -m mypy provisioning.py
python -m bandit provisioning.py
```

Identified findings should be resolved or evaluated and justified.

Intentional deviations associated with the application's architecture, SecureCRT runtime objects and established operational mechanisms must be considered when evaluating findings.

Refer to [Development guidelines](Development-guidelines) for additional information.

## Unit testing

Unit testing should be considered for functionality that can be isolated from SecureCRT and external infrastructure systems.

Suitable functionality may include:

- Input validation.
- Regular expression processing.
- IP address and network calculations.
- MAC address normalization.
- Hostname validation.
- Configuration data processing.
- Data transformation.
- API request construction.
- API response interpretation.
- File content validation.

Where practical, isolated functions should be designed to support testing without requiring access to production infrastructure.

### External dependencies

Mock objects and representative test data may be used to simulate external dependencies.

This may include:

- API responses.
- Configuration files.
- Authentication results.
- SecureCRT runtime objects.
- Device command output.
- File system operations.

Simulated responses should include both expected and unexpected data structures.

Mock-based testing does not replace functional testing against actual infrastructure systems and network devices.

## Functional testing

Functional testing verifies that individual application operations behave as intended.

Testing should cover the complete execution of the affected operation, including:

- Operation initialization.
- User input.
- Input validation.
- Authentication and authorization.
- Interaction with target devices and infrastructure systems.
- Processing of returned information.
- Configuration changes.
- Operational feedback.
- Resource cleanup.
- Verification of the final result.

Functional testing should consider both normal operational scenarios and known edge cases.

### Device provisioning

Device provisioning should be tested against representative supported network device models.

Testing should verify applicable functionality, including:

- Device identification.
- Initial device state.
- Serial console communication.
- Device model-specific behavior.
- IP address allocation.
- Firmware compatibility.
- Standardized configuration.
- Management connectivity.
- Registration in supporting infrastructure systems.
- DNS record creation.
- Configuration persistence.
- Operational logging.

The final device configuration and associated infrastructure system records should be verified independently of the application's reported result.

### Device management

Testing of device management operations should verify that changes are applied consistently across the affected systems.

Applicable operations include:

- Device registration.
- Device removal.
- Device renaming.
- Firmware upgrades.
- Restoration of monitoring functionality.

Testing should verify both the intended changes and the absence of unintended changes to unrelated objects.

### Interface and VLAN configuration

Testing should verify:

- Correct identification of the target device.
- Correct identification of the target interface.
- Validation of interface names.
- Validation of VLAN identifiers.
- Application of standardized configuration.
- Handling of existing interface configuration.
- Device model-specific differences.
- Configuration persistence.
- Expected connectivity and authorization behavior.

Where applicable, the resulting configuration should be compared against the intended standardized configuration.

### Endpoint management

Testing of endpoint-related functionality should verify:

- MAC address validation and normalization.
- Retrieval of existing endpoint information.
- Creation of new endpoints.
- Modification of existing endpoints.
- Correct assignment of endpoint groups.
- Handling of existing or duplicate endpoint records.
- Handling of invalid or unavailable endpoint information.
- Appropriate authentication and authorization.

The resulting endpoint information should be verified in Cisco ISE.

### Bulk operations

Bulk operations require particular attention because incorrect behavior may affect multiple production devices.

Testing should verify:

- Input file validation.
- Target device identification.
- Command validation.
- Connection handling.
- Command execution.
- Progress reporting.
- Handling of unreachable devices.
- Handling of unexpected device responses.
- Behavior when execution is interrupted.
- Identification of successfully and unsuccessfully processed devices.
- Configuration persistence where applicable.

Bulk operations should initially be tested against a limited number of non-production or otherwise approved test devices.

> [!WARNING]
> Changes affecting bulk operations must not be validated for the first time through unrestricted execution against production infrastructure.

### Certificate management

Testing of certificate-related functionality should verify applicable aspects of:

- Private key generation.
- Certificate signing request generation.
- Subject information.
- Cryptographic algorithm selection.
- Certificate and private key association.
- Certificate chain handling.
- PFX generation.
- Password protection.
- File permissions and secure storage.
- Handling of invalid or incompatible input files.

Generated cryptographic material should be validated using appropriate independent tools where practical.

Test certificates and private keys must not be confused with production cryptographic material.

## SecureCRT terminal communication testing

SecureCRT terminal communication is a particularly important area of functional and compatibility testing.

Changes affecting terminal communication should be validated against representative network devices, software versions and connection types.

Testing should consider:

- Serial console connections.
- SSH connections.
- Different command execution times.
- Different terminal output formats.
- Expected and unexpected command prompts.
- Terminal buffer behavior.
- Command echo behavior.
- Incomplete or delayed responses.
- Connection interruptions.
- Device restart behavior.
- Session and tab management.

### Timing and synchronization

Established combinations of `Send()`, `WaitForString()`, `ReadString()` and `Sleep()` must be preserved unless alternative implementations have been validated through practical testing.

Testing should verify that:

- Commands are transmitted at the appropriate time.
- Characters are not lost during transmission.
- Expected responses are received.
- Terminal output is processed correctly.
- Subsequent commands are not transmitted prematurely.
- The application correctly identifies completion of device operations.

Testing against a single device or connection type may not be sufficient when modifying shared terminal communication functions.

Refer to [Architecture](Architecture) for the rationale behind established timing and synchronization mechanisms.

## Integration testing

Integration testing verifies communication and operational behavior between the application and supporting infrastructure systems.

Testing should cover applicable functionality within:

- Cisco Identity Services Engine.
- Cisco Catalyst Center.
- Microsoft Active Directory.
- Microsoft PowerShell.
- SolarWinds.
- Cisco Firepower Management Center.
- Passbolt.

For each affected integration, testing should consider:

- Network connectivity.
- Authentication.
- Authorization.
- Certificate validation.
- API request construction.
- API response processing.
- Creation, modification and removal of objects.
- Unexpected response structures.
- Unavailable services.
- Connection and response timeouts.

### Verification of external changes

Successful API communication does not necessarily establish that the intended operation has been completed.

Where an operation modifies an external system, the resulting state should be verified independently where practical.

This may include:

- Retrieving the modified object through an API.
- Reviewing the object through the system's administrative interface.
- Verifying associated configuration or operational state.
- Confirming that dependent services function as expected.

### Cross-system operations

Operations involving multiple independent infrastructure systems should be tested for both successful and partially completed execution.

Testing should verify that:

- Dependencies between operational steps are handled correctly.
- Completed changes can be identified.
- Incomplete changes are reported.
- Remaining manual actions can be determined.
- Uncertain operation outcomes are handled appropriately.
- Repeating an operation does not unnecessarily introduce duplicate objects or conflicting configuration.

Refer to [Integrations](Integrations) for information about individual infrastructure systems.

## Credential management testing

Changes affecting credential management require particular consideration due to their security implications and impact on other application functionality.

Testing should cover applicable scenarios, including:

| Scenario | Expected behavior |
|---|---|
| Valid Passbolt authentication | Authentication completes successfully. |
| Invalid authentication information | Authentication fails without exposing sensitive information. |
| Missing private key | The missing prerequisite is identified. |
| Invalid private key | Authentication does not proceed incorrectly. |
| Multi-factor authentication required | The required authentication step is presented. |
| Multi-factor authentication cancelled | The operation terminates or recovers appropriately. |
| Missing credential resource | The missing resource is identified. |
| Insufficient resource permissions | Unauthorized access is prevented. |
| Invalid target system credentials | The authentication failure is reported appropriately. |
| Passbolt unavailable | Applicable offline functionality is available when its prerequisites are fulfilled. |
| Invalid offline credential data | Invalid data is not used as valid authentication information. |

Testing must also verify that credentials, authentication tokens and cryptographic material are not unnecessarily exposed through logs, temporary files or error messages.

Refer to [Credential management](Credential-management).

## Authorization testing

Application authorization must be verified when introducing new menu options or modifying existing permission requirements.

Testing should cover:

- Users with the required authorization.
- Users without the required authorization.
- Interactive menu execution.
- Direct execution through script arguments.
- Hidden menu functions.
- Developer-restricted functionality.
- Operations requiring privileged credentials.

The application must enforce applicable authorization requirements independently of whether an operation is visible in the main menu.

Hidden functionality must not be treated as an authorization mechanism.

Authorization enforced by target infrastructure systems must also be considered.

## Configuration and file handling testing

Changes affecting configuration files or file handling should be tested using representative valid and invalid data.

Testing should cover applicable scenarios, including:

- Valid configuration files.
- Missing configuration files.
- Invalid JSON syntax.
- Missing required properties.
- Unexpected data types.
- Incompatible configuration structures.
- Insufficient file permissions.
- Unavailable shared files.
- Invalid operation-specific input files.
- Existing output files.
- Interrupted file writes.
- User-specific configuration persistence.

Changes to configuration structures should be tested together with the application version that consumes them.

Existing user-specific configuration should be preserved where practical.

Refer to [Configuration files](Configuration-files).

## Dependency testing

Changes to Python dependencies or dependency management functionality should be tested before operational deployment.

Testing should cover applicable scenarios, including:

- Initial installation of required packages.
- Execution with existing packages.
- Installation of missing packages.
- Package updates.
- Unavailable package repositories.
- Certificate trust issues.
- Insufficient installation permissions.
- Incompatible package versions.
- Changes to transitive dependencies.

Dependency changes should also be evaluated against the application functions that use the affected packages.

Successful package installation does not establish functional compatibility.

## Regression testing

Regression testing verifies that changes do not negatively affect existing functionality.

The scope of regression testing should consider:

- Modified functions.
- Functions that depend on the modified functionality.
- Shared utility functions.
- Shared configuration structures.
- Authentication and credential management.
- Application initialization.
- Existing menu options.
- External system integrations.

Changes to shared functions may require broader regression testing than changes isolated to individual menu operations.

### Core regression scenarios

The following areas should be considered when preparing regression tests:

| Area | Verification |
|---|---|
| Application startup | Initialization completes with valid prerequisites. |
| Dependency management | Required packages remain available and compatible. |
| Configuration loading | Shared and user-specific configuration remains accessible. |
| Credential management | Required authentication and credential retrieval function correctly. |
| Main menu | Available operations are discovered and displayed correctly. |
| Authorization | Unauthorized operations cannot be executed. |
| Direct execution | Valid menu arguments initiate the intended operations. |
| Serial communication | Supported serial connections function correctly. |
| SSH communication | Supported SSH connections function correctly. |
| Session management | Sessions and tabs remain in an appropriate state. |
| Infrastructure integrations | Representative API operations function correctly. |
| Error handling | Expected failures are handled predictably. |

Additional regression scenarios should be selected according to the scope and potential impact of the change.

## Compatibility testing

Compatibility testing verifies that application functionality remains operational across supported environments.

The following compatibility dimensions should be considered:

| Dimension | Examples |
|---|---|
| Operating system | Supported Windows environments. |
| SecureCRT | Supported application versions and scripting behavior. |
| Python | Supported Python versions and language features. |
| Python dependencies | Package versions and dependency compatibility. |
| Network devices | Supported device models and hardware characteristics. |
| Network operating systems | Supported software versions and CLI behavior. |
| Connection types | Serial console and SSH. |
| Infrastructure systems | Deployed software versions and API behavior. |
| Authentication | Supported authentication and authorization mechanisms. |
| Configuration | Compatible configuration structures and data types. |

Testing every possible combination may not be practical.

Representative combinations should be selected based on operational usage, known compatibility differences and the scope of the change.

Known compatibility limitations should be documented.

## Negative testing

Negative testing verifies application behavior when expected prerequisites are not fulfilled or unexpected conditions occur.

Examples include:

| Test condition | Expected behavior |
|---|---|
| Invalid user input | Input is rejected before inappropriate changes are initiated. |
| User cancellation | The operation terminates appropriately. |
| Missing configuration | The missing prerequisite is identified. |
| Unsupported device | The operation does not proceed with unsupported assumptions. |
| Unreachable device | The connection failure is handled appropriately. |
| Invalid credentials | Authentication failure is reported without exposing credentials. |
| Insufficient permissions | Unauthorized operations are prevented. |
| Unexpected API response | Invalid response data is not processed as valid data. |
| Connection timeout | The operation terminates or recovers within an appropriate time. |
| Partial execution | Completed and incomplete changes can be identified. |
| Unexpected terminal output | The application does not incorrectly report successful execution. |

Negative testing should be designed to avoid unnecessary impact on production infrastructure.

## Security testing

Security-related functionality should be evaluated throughout development and testing.

Testing should consider:

- Authentication and authorization.
- Separation of standard and privileged accounts.
- Certificate validation.
- Handling of sensitive information.
- Protection of cryptographic material.
- Input validation.
- Secure file handling.
- Logging and diagnostic output.
- Third-party dependency risks.
- Prevention of unintended command execution.
- Behavior when security-related prerequisites are not fulfilled.

Static security analysis should be complemented by functional verification of security-related behavior.

Test data should not contain production credentials or other sensitive information unless explicitly required and appropriately protected.

## Risk-based testing

Testing requirements should be proportionate to the potential operational impact of the change.

| Risk level | Examples | Recommended testing |
|---|---|---|
| Low | Documentation, comments and minor presentation changes. | Review and applicable static analysis. |
| Moderate | Input validation, isolated utility functions and individual read-only operations. | Static analysis, targeted functional testing and relevant regression testing. |
| High | Authentication, shared communication functions, API write operations and device configuration. | Static analysis, functional testing, regression testing and applicable compatibility or security testing. |
| Critical | Destructive operations, bulk configuration changes and changes affecting multiple infrastructure systems. | Comprehensive testing, representative operational validation and verified recovery procedures. |

Risk classification should consider the actual consequences of incorrect behavior rather than the number of source code lines modified.

A minor change to a shared function may have a significant operational impact.

## Test environments

Testing should preferably be performed using non-production infrastructure or an environment specifically approved for testing.

A representative test environment may include:

- Supported network device models.
- Serial console and SSH connectivity.
- Representative network operating system versions.
- Appropriate test accounts.
- Representative configuration files.
- Test objects in supporting infrastructure systems.
- Non-sensitive test data.

Where dedicated test environments are unavailable, testing in production must be carefully controlled and subject to applicable operational and change management requirements.

### Production testing

Production testing should only be performed when justified and appropriately controlled.

Before testing in production:

- Evaluate the potential operational impact.
- Identify affected devices and services.
- Obtain required authorization.
- Define the expected result.
- Establish appropriate recovery procedures.
- Limit the scope of the test.
- Ensure that applicable change management requirements have been fulfilled.

Production infrastructure must not be used for uncontrolled experimentation.

## Test documentation

Significant test activities should be documented to support traceability, knowledge transfer and future regression testing.

A test record should contain applicable information from the following table:

| Field | Description |
|---|---|
| Test identifier | Unique reference to the test. |
| Application version | Version or revision being tested. |
| Test date | Date of execution. |
| Tester | Person performing the test. |
| Test objective | Functionality or behavior being verified. |
| Menu option | Affected operation, where applicable. |
| Environment | Relevant execution and infrastructure environment. |
| Device model | Affected network device model. |
| Software version | Relevant device or infrastructure software version. |
| Prerequisites | Conditions required before execution. |
| Test procedure | Steps performed during testing. |
| Expected result | Intended behavior or operational outcome. |
| Actual result | Observed behavior or operational outcome. |
| Status | Test result classification. |
| Evidence | Relevant and appropriately sanitized diagnostic information. |
| Remarks | Identified limitations, deviations or follow-up actions. |

### Test status

The following test status classifications should be used:

| Status | Description |
|---|---|
| Pass | The expected result has been verified. |
| Fail | The actual result differs from the expected result. |
| Blocked | Testing cannot be completed due to an unavailable prerequisite or dependency. |
| Not tested | The test has not been performed. |
| Not applicable | The test is not relevant to the evaluated change. |

A test must not be classified as successful when the actual operational outcome has not been verified.

## Release validation

Before a new application version is released, the relevant validation activities should be completed.

The following checklist should be considered:

- [ ] Applicable static code analysis has been performed.
- [ ] Identified findings have been resolved or justified.
- [ ] Modified functionality has been functionally tested.
- [ ] Relevant regression testing has been completed.
- [ ] Compatibility implications have been evaluated.
- [ ] Security implications have been evaluated.
- [ ] Configuration changes have been validated.
- [ ] Dependency changes have been validated.
- [ ] Expected failure scenarios have been considered.
- [ ] Operational outcomes have been verified.
- [ ] Known limitations and outstanding issues have been documented.
- [ ] Appropriate recovery procedures are available.
- [ ] Relevant documentation has been updated.
- [ ] Application version information has been updated.

Unresolved findings and incomplete testing should be evaluated according to their potential operational impact before release.

Release decisions should be based on available evidence rather than the absence of reported errors.

Refer to [Release management](Release-management).

## Continuous improvement

Testing practices should evolve alongside the application.

Identified defects, operational incidents and compatibility issues should be evaluated to determine whether additional test scenarios are required.

Where practical, previously identified defects should be represented by regression tests to reduce the risk of recurrence.

Testing procedures should remain proportionate, maintainable and aligned with the application's operational requirements.

The objective is not to maximize the number of tests, but to provide sufficient confidence in the application's operational reliability, security and compatibility.

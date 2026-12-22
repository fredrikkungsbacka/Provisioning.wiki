# Usage

## Overview

The Cisco Provisioning Script provides a centralized interface for performing standardized network management operations through SecureCRT.

The application supports both interactive execution through its main menu and direct execution of individual operations through script arguments.

Before using the application, ensure that the workstation meets the requirements described in [Requirements](Requirements) and has been configured according to [Installation](Installation).

## Starting the application

1. Start SecureCRT.
2. Open the **Script** menu.
3. Select **Run**.
4. Locate and select `provisioning.py`.
5. Allow the application to complete its initialization.

The application verifies its operating environment and prepares the functionality required for operational use.

Any reported initialization errors should be resolved before proceeding.

## Application initialization

During initialization, the application performs checks and preparations related to its operating environment.

These include:

- Verification of required application files.
- Loading of shared and user-specific configuration.
- Verification of Python dependencies.
- Preparation of credential management functionality.
- Determination of user permissions.
- Preparation of the main menu.

The initialization time may vary depending on the availability of required files, dependencies and supporting services.

### Dependency management

Required third-party Python packages are automatically verified and maintained by the application.

Scheduled dependency checks and updates are performed once per month to minimize the impact on normal application startup.

Missing Python packages are installed automatically when required.

Internet connectivity to the configured Python package repositories is required when packages need to be installed or updated.

The application may therefore take longer to initialize during the first execution or scheduled dependency maintenance.

Manual installation and maintenance of individual Python packages are normally not required.

## Interactive execution

### Main menu

Once initialization is complete, the application displays its main menu.

The available operations are determined by:

- The user's authorization group memberships.
- The permission requirements of individual operations.
- The visibility settings of individual menu functions.

Each displayed operation is identified by a unique menu option number and a descriptive title.

Select an operation by clicking its corresponding numbered button.

The selected operation is initiated immediately. Additional input, confirmation or configuration dialogs are displayed where required.

Select **Cancel** or press **Escape** to close the main menu without initiating an operation.

### Menu organization

Menu options are organized into functional areas to simplify navigation.

| Operational area | Functionality |
|---|---|
| Device provisioning and management | Installation, registration, removal, renaming and software upgrades. |
| Interface and VLAN configuration | Standardized interface configuration and VLAN management. |
| Endpoint management | Creation and modification of endpoints in Cisco ISE. |
| Operational diagnostics | Retrieval of device, interface and endpoint information. |
| Session management | Establishment and management of serial console and SSH sessions. |
| Bulk operations | Execution of standardized commands across multiple devices. |
| Application information | Application information and documentation. |
| Developer utilities | Supporting functionality for development and maintenance. |
| Certificate management | Generation and processing of certificates and cryptographic material. |

Refer to [Menu options](Menu-options) for detailed descriptions of individual operations.

### Menu behavior

Depending on the selected operation, the application may return to the main menu after execution or terminate the script.

This behavior is defined individually for each menu function.

Closing the main menu does not necessarily disconnect existing SecureCRT sessions.

## Direct execution

Individual operations can be initiated directly by supplying the corresponding menu option number as a script argument.

This allows frequently used operations to be accessed without navigating through the main menu.

Direct execution is subject to the same application-level authorization requirements as interactive execution.

### SecureCRT Button Bar

The SecureCRT Button Bar provides convenient access to frequently used operations.

To configure a button:

1. Enable the Button Bar in SecureCRT if it is not already visible.
2. Create a new button.
3. Select **Run Script** as the button function.
4. Specify the path to `provisioning.py`.
5. Enter the desired menu option number in the arguments field.
6. Assign a descriptive label to the button.
7. Save the button configuration.

The following examples illustrate possible Button Bar configurations:

| Button label | Argument | Operation |
|---|---|---|
| Provision device | `2` | Provisioning of new device. |
| Upgrade device | `9` | Upgrade of device. |
| Access port | `11` | Make one access port. |
| Add VLAN | `16` | Add VLAN to switch. |
| Client details | `30` | Show client details from MAC. |
| Serial 9600 | `40` | Connect all serial ports with 9600 baud. |
| Serial 115200 | `41` | Connect all serial ports with 115200 baud. |
| SSH | `42` | Connect one SSH session. |
| Quickfix | `50` | Run quickfix on multiple devices. |

Button labels may be customized according to individual preferences.

> [!NOTE]
> Direct execution bypasses the main menu but does not bypass application authorization, operation-specific prerequisites or confirmation dialogs implemented by the selected operation.

Refer to [Menu options](Menu-options) for available operation numbers.

## Device connectivity

The application supports communication with network devices through serial console and SSH connections.

The required connection type depends on the selected operation and the current state of the target device.

### Serial console

Serial console connectivity is primarily used for operations that require direct access to a network device, including devices that have not yet been configured for network connectivity.

Before initiating a serial console operation:

- Connect a supported USB-to-serial adapter.
- Verify that the adapter is recognized by Windows.
- Connect the console cable to the intended network device.
- Ensure that the appropriate serial communication settings are used.

The following operations can be used to establish serial console sessions:

| Menu option | Function |
|---|---|
| 40 | Connect all serial ports with 9600 baud. |
| 41 | Connect all serial ports with 115200 baud. |

Refer to [Requirements](Requirements) for supported adapter manufacturers.

### SSH

SSH connectivity is used for operations involving network devices that are already accessible through the network.

Before initiating an SSH-based operation, verify that:

- The target device is reachable.
- SSH access is available.
- Valid authentication credentials are available.
- The account has the required administrative permissions.

Menu option 42 can be used to establish an SSH session.

### Existing sessions

Some operations use an existing SecureCRT session, while others establish their own connections.

Ensure that the correct session and target device are selected before initiating an operation that modifies device configuration.

The connection requirements of individual operations are described in [Menu options](Menu-options).

## User interaction

The application uses graphical dialogs to collect input, present information and request confirmation.

### Input dialogs

Input dialogs may request information such as:

- Device hostnames.
- IP addresses.
- MAC addresses.
- Interface names.
- VLAN identifiers.
- Configuration parameters.
- File locations.
- Authentication information.

Input requirements depend on the selected operation.

Where input validation is implemented, invalid values must be corrected before the operation can proceed.

### Selection dialogs

Selection dialogs provide predefined choices based on available functionality, configuration data or information retrieved from infrastructure systems.

Predefined selections should be used where available to reduce manual input and ensure consistency.

### Confirmation dialogs

Some operations require explicit confirmation before changes are initiated.

Review the presented information carefully before confirming an operation.

Particular attention should be given to operations involving:

- Removal of device configuration.
- Device provisioning.
- Firmware upgrades and device restarts.
- Deletion of infrastructure system records.
- Interface and VLAN configuration changes.
- Bulk configuration changes.
- Export of sensitive information.

The presence of a confirmation dialog does not remove the user's responsibility to verify the intended operation and its target.

### Cancellation

An operation may be cancelled where cancellation functionality is provided.

Cancellation before an operation begins normally prevents the requested changes from being initiated.

Cancellation after an operation has started does not necessarily reverse changes that have already been applied.

> [!CAUTION]
> Cancellation must not be interpreted as automatic rollback. Verify the current state of affected devices and infrastructure systems if an operation is interrupted.

## Credential management

The application uses Passbolt to retrieve authentication information required by supported operational workflows.

Depending on the selected operation and available authentication state, the user may be required to authenticate against Passbolt or complete multi-factor authentication.

Credentials retrieved from Passbolt are used according to the requirements of the selected operation.

Standard and privileged accounts are maintained separately.

Users must ensure that their personal credential resources contain valid and current authentication information.

When an Active Directory or Cisco ISE password is changed, the corresponding credential resource in Passbolt must also be updated.

### Offline credential access

The application supports offline credential access when the required offline credential data is available.

Offline credential access provides limited operational continuity when Passbolt is unavailable.

It does not replace connectivity to target devices or supporting infrastructure systems.

Offline credential data must be handled in accordance with applicable information security requirements.

Refer to [Credential management](Credential-management) for additional information.

## Operational workflow

The following general workflow should be followed when performing operations that modify network devices or supporting infrastructure systems.

### Before execution

- Identify the intended target device or infrastructure object.
- Select the appropriate menu option.
- Review operation-specific prerequisites.
- Verify that required configuration data is available.
- Verify that appropriate credentials and permissions are available.
- Evaluate the potential operational impact.
- Ensure that applicable change management requirements have been fulfilled.

### During execution

- Review information presented by the application.
- Provide requested input accurately.
- Verify target information before confirming changes.
- Monitor application and terminal output.
- Allow the operation to complete without unnecessary interruption.
- Avoid manually interacting with terminal sessions controlled by the application unless explicitly requested.

### After execution

- Review the reported operation result.
- Verify that the intended changes have been applied.
- Verify relevant infrastructure system records where applicable.
- Confirm that affected services function as expected.
- Complete any remaining manual actions.
- Review available logs if required.

Successful application execution does not necessarily establish that all affected services function correctly.

Operational verification remains an important part of the overall workflow.

## Bulk operations

Bulk operations allow standardized commands to be executed across multiple network devices.

These operations may significantly reduce the time required to perform recurring configuration changes.

However, they may also increase the operational impact of incorrect input or configuration.

Before initiating a bulk operation:

1. Verify the list of target devices.
2. Review all commands to be executed.
3. Evaluate the potential operational impact.
4. Test the intended commands against a representative device.
5. Ensure that an appropriate recovery procedure is available.
6. Confirm that applicable change management requirements have been fulfilled.

During execution, monitor the reported progress and results.

After execution, verify that the intended changes have been applied to the affected devices.

> [!WARNING]
> Bulk operations may affect multiple production devices within a short period of time. Input files and commands must be reviewed carefully before execution.

Refer to menu option 50 in [Menu options](Menu-options).

## Logging and operational feedback

The application provides operational feedback through graphical dialogs, SecureCRT terminal output and log files where applicable.

Device provisioning activity is recorded in:

`Documents\SecureCRT\Logs\Provisioning_YYMMDD.log`

Logging behavior may differ between individual operations.

Available logs and terminal output should be reviewed when investigating unexpected behavior or unsuccessful operations.

Logs may contain sensitive infrastructure information and must be handled accordingly.

## Handling unsuccessful operations

If an operation fails:

1. Review the error message and available output.
2. Identify the operation or processing step that failed.
3. Verify the current state of affected devices and infrastructure systems.
4. Determine whether any changes have already been applied.
5. Resolve the identified issue.
6. Determine whether the operation can safely be repeated.

Do not repeatedly execute an unsuccessful operation without understanding its current state and potential consequences.

Some operations modify multiple independent infrastructure systems and may therefore be partially completed when an error occurs.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) for additional guidance.

## Operational responsibilities

The application assists users in performing standardized network management operations.

It does not replace:

- Technical knowledge of the affected infrastructure.
- Authorization to perform the requested operation.
- Applicable change management procedures.
- Operational risk assessment.
- Verification of completed changes.
- Information security responsibilities.

Users remain responsible for selecting appropriate operations, verifying input and evaluating the consequences of changes.

## Related documentation

| Page | Description |
|---|---|
| [Requirements](Requirements) | Technical and operational prerequisites. |
| [Installation](Installation) | Workstation preparation and application installation. |
| [Menu options](Menu-options) | Detailed descriptions of individual operations. |
| [Credential management](Credential-management) | Authentication and credential handling. |
| [Supported devices](Supported-devices) | Supported network devices and model-specific considerations. |
| [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) | Troubleshooting guidance and technical limitations. |
| [Information security](Information-security) | Secure handling of information and operational resources. |

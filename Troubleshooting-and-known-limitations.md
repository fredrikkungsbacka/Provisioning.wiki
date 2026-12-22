# Troubleshooting and known limitations

This section provides guidance for troubleshooting the Cisco Provisioning Script and describes known technical and operational limitations.

Before troubleshooting an individual operation, ensure that the application environment meets the requirements described in [Requirements](Requirements) and has been configured according to [Installation](Installation).

## General troubleshooting

When an operation fails or behaves unexpectedly:

1. Read the error message provided by the application.
2. Verify that the required prerequisites are fulfilled.
3. Verify connectivity to the target device and supporting infrastructure systems.
4. Verify that the required credentials and permissions are valid.
5. Review available terminal output and log files.
6. Determine whether the operation has been partially completed.
7. Resolve the identified issue before repeating the operation.

> [!WARNING]
> An unsuccessful operation does not necessarily mean that no changes have been applied. Always verify the current state of affected devices and infrastructure systems before repeating an operation that modifies configuration or external objects.

## Application startup

### The script fails to start

Possible causes include:

- Missing or incompatible Python installation.
- Incorrect SecureCRT configuration.
- Missing or inaccessible configuration files.
- Invalid JSON configuration.
- Missing Python dependencies.
- Insufficient file system permissions.
- Unavailable shared application files.

**Troubleshooting**

Verify that Python is accessible from a Windows Command Prompt:

```cmd
python --version
where python
python -m pip --version
```

Verify that the Network Team's shared document library is accessible through Windows File Explorer.

Ensure that the required application and configuration files are available and that SecureCRT has been configured correctly.

Refer to [Installation](Installation) and [Configuration files](Configuration-files).

### Application startup takes longer than expected

The application periodically verifies and updates its Python dependencies.

Startup may therefore take longer when:

- The application is executed for the first time.
- Scheduled dependency maintenance is performed.
- Required Python packages are missing.
- Shared files need to be retrieved through OneDrive.
- External services respond slowly.

Allow dependency verification and installation to complete before restarting the application.

### A menu option is not available

The availability of menu options is determined by the application's authorization logic and the visibility settings of individual menu functions.

Verify that the current user belongs to the appropriate authorization groups.

Some operations are intentionally restricted to developers or users with specific permissions.

Refer to [Menu options](Menu-options).

## Python dependencies

### Python packages cannot be installed or updated

Possible causes include:

- Unavailable internet connectivity.
- Restricted access to Python package repositories.
- Certificate trust issues.
- Insufficient permissions.
- Incompatible Python packages.
- An incorrect Python installation.

**Troubleshooting**

Verify that pip is accessible:

```cmd
python -m pip --version
```

Verify that the current user has permission to install packages within the applicable Python environment.

Ensure that the configured package repositories are accessible and that certificate validation functions correctly.

Do not disable certificate validation to bypass dependency installation errors.

### Functionality fails after a dependency update

New versions of Python packages may introduce changes that affect application compatibility.

Record the affected operation, error message and installed package versions.

The installed Python packages can be listed using:

```cmd
python -m pip list
```

Dependency compatibility issues should be investigated by the application maintainers.

Avoid independently modifying shared dependency definitions or installing unapproved package versions.

## Credential management

### Authentication against Passbolt fails

Possible causes include:

- Incorrect Passbolt authentication information.
- Missing or invalid exported private key.
- Incorrect private key protection credentials.
- Unavailable Passbolt services.
- Insufficient resource permissions.
- Incomplete multi-factor authentication.
- Changes to Passbolt authentication mechanisms.

**Troubleshooting**

1. Verify that Passbolt is accessible.
2. Verify that authentication through the Passbolt web interface succeeds.
3. Verify that the exported private key is available in the designated directory.
4. Verify that the required personal and shared credential resources are accessible.
5. Complete multi-factor authentication when requested.

Refer to [Installation](Installation) for information about configuring Passbolt.

### Authentication against an infrastructure system fails

Successful authentication against Passbolt does not necessarily mean that the credentials retrieved from Passbolt are valid for the target infrastructure system.

Verify that the corresponding credential resource contains current authentication information.

The following personal credential resources are used by the application:

| Resource name | Associated credentials |
|---|---|
| `AD Admin` | Privileged Active Directory account. |
| `AD User` | Standard Active Directory account. |
| `ISE User` | Standard Cisco ISE account. |
| `ISE Admin` | Privileged Cisco ISE account. |

> [!IMPORTANT]
> When the password associated with an Active Directory or Cisco ISE account is changed, the corresponding credential resource in Passbolt must also be updated.

Avoid repeatedly attempting authentication with credentials that may be invalid, as this may result in account lockout.

### The exported Passbolt private key is no longer valid

Changes to the Passbolt private key or its protection may require the locally stored private key to be replaced.

Export the current private key according to the instructions in [Installation](Installation).

Ensure that the previous private key is handled securely.

### Offline credential access is unavailable

Offline credential access depends on the availability and validity of the application's offline credential data.

Possible causes include:

- Missing offline credential data.
- Invalid or inaccessible offline credential data.
- Credentials that have changed since the offline data was generated.
- Insufficient permissions to access required local files.

Restore normal connectivity to Passbolt where possible.

Offline credential access must not be considered a replacement for maintaining valid and current credentials in Passbolt.

## Serial console communication

### A USB-to-serial adapter is not detected

Possible causes include:

- Missing or incorrect device driver.
- Unsupported adapter.
- Incorrectly connected adapter.
- USB connectivity issues.
- An assigned COM port that is already in use.

**Troubleshooting**

1. Disconnect and reconnect the adapter.
2. Open Windows Device Manager.
3. Verify that the adapter is detected.
4. Verify that a COM port has been assigned.
5. Verify that the correct device driver is installed.
6. Ensure that the COM port is not occupied by another application or session.

Supported adapter manufacturers and driver installation instructions are described in [Requirements](Requirements) and [Installation](Installation).

### Serial console output is unreadable

Possible causes include:

- Incorrect baud rate.
- Incorrect serial communication settings.
- Cable or adapter issues.
- Device-specific console configuration.

Verify the serial communication requirements of the target device.

The following menu options can be used to establish serial console sessions:

| Menu option | Function |
|---|---|
| 40 | Connect all serial ports with 9600 baud. |
| 41 | Connect all serial ports with 115200 baud. |

### Terminal output is incomplete or commands are not executed correctly

Network devices may differ in their handling of terminal input, output buffers and command execution timing.

Possible symptoms include:

- Missing characters.
- Incomplete command output.
- Unexpected command prompts.
- Command execution timeouts.
- Unexpected configuration results.

Verify the current state of the device before continuing.

Record the affected device model, software version, connection type and terminal output.

Changes to terminal communication mechanisms must be validated through practical functional testing.

## SSH connectivity

### An SSH connection cannot be established

Possible causes include:

- Incorrect IP address or hostname.
- Unavailable target device.
- Network connectivity issues.
- Restricted SSH access.
- Invalid credentials.
- Unsupported SSH algorithms.
- Device-specific SSH configuration.

Verify that the target device is reachable and that SSH access is permitted.

Attempt to establish a manual SSH session through SecureCRT to determine whether the issue is related to the application or the underlying connectivity and authentication mechanisms.

### SSH authentication succeeds but commands fail

Successful SSH authentication does not necessarily grant permission to execute all administrative commands.

Verify that the account has the required privileges and that command authorization policies permit the intended operation.

Review the device's terminal output for authorization errors or unexpected command prompts.

## Infrastructure system integrations

### An API operation fails

Possible causes include:

- Unavailable infrastructure system.
- Network connectivity issues.
- Invalid authentication credentials.
- Insufficient API permissions.
- Certificate validation issues.
- Changes to API behavior.
- Invalid or unexpected response data.

Verify that the affected infrastructure system is accessible and that the required API functionality is available.

Review the error message and determine whether the issue is related to connectivity, authentication, authorization or application compatibility.

Refer to [Integrations](Integrations) for information about individual infrastructure systems.

### An integration fails after a system upgrade

Infrastructure system upgrades may introduce changes to:

- Authentication mechanisms.
- API endpoints.
- Request parameters.
- Response structures.
- Supported operations.
- Object identifiers.
- Authorization requirements.

Record the affected system, its software version and the operation that fails.

Integration compatibility must be investigated and validated before the affected functionality is returned to normal operational use.

### An operation is only partially completed

Some operations modify multiple independent infrastructure systems.

For example, device provisioning may involve:

- IP address reservation in SolarWinds IPAM.
- Configuration of the target network device.
- Registration in Cisco ISE.
- Creation of DNS records.

If an operation fails before all steps have been completed, previously completed changes may remain in effect.

**Troubleshooting**

1. Identify the step at which the operation failed.
2. Review available application and terminal output.
3. Verify the current state of each affected infrastructure system.
4. Identify completed and incomplete changes.
5. Determine whether the remaining actions should be completed manually or through an appropriate application operation.

> [!CAUTION]
> Do not assume that changes have been automatically rolled back. Repeating an operation without verifying the current state may create duplicate objects, conflicting configuration or additional operational issues.

## Device provisioning

### The device is not in the expected initial state

Automated provisioning requires the target device to meet the prerequisites of the selected provisioning operation.

Existing configuration, unexpected startup behavior or device-specific differences may prevent successful provisioning.

Verify that:

- The device model is supported.
- The device is in the expected initial configuration state.
- Serial console communication functions correctly.
- The required network and device model definitions are available.

Refer to [Menu options](Menu-options) for provisioning prerequisites.

### The requested hostname or IP address is already in use

Verify the existing records in the relevant infrastructure systems before proceeding.

An existing record may represent an active device, a previously deployed device or an incomplete earlier provisioning operation.

Do not remove existing records without establishing their ownership and operational purpose.

### A firmware upgrade fails

Possible causes include:

- Insufficient flash storage.
- Unavailable or incompatible software image.
- File transfer failure.
- Device-specific upgrade requirements.
- Unexpected device behavior.

Verify the current software version, available storage and device state.

Do not initiate a reboot or repeat the upgrade until the current state of the device has been established.

### Provisioning completes but the device is not reachable

Verify the device configuration through its serial console.

Review the applicable management VLAN, IP address, gateway, uplink configuration and physical connectivity.

Verify that corresponding infrastructure records are correct.

Successful completion of individual provisioning steps does not necessarily establish end-to-end network connectivity.

## Bulk operations

### A bulk operation stops unexpectedly

Bulk operations may be interrupted by command validation errors, connectivity issues or unexpected device responses.

Devices processed before the failure may already have been modified.

Review the available output and determine:

- Which devices were processed successfully.
- Which devices may have been partially configured.
- Which devices have not yet been processed.
- Whether configuration changes have been saved.

Verify the current configuration of affected devices before repeating the operation.

> [!CAUTION]
> Repeating a bulk operation may apply the same configuration changes more than once. Only repeat the operation when its behavior and consequences are understood.

## Known technical limitations

### SecureCRT execution environment

The application depends on the SecureCRT Python scripting environment and its runtime objects.

This introduces architectural and technical limitations that differ from those of standalone Python applications.

The application must therefore be executed within its intended SecureCRT environment.

### Terminal communication

CLI-based automation depends on predictable command prompts, device responses and terminal behavior.

Differences between device models, operating systems and software versions may affect the reliability of automated terminal communication.

Timing and synchronization mechanisms are intentionally used to accommodate these differences.

### Supported device models

Automated device provisioning and model-specific configuration are limited to devices defined in the centralized device model configuration.

A device being manufactured by Cisco does not automatically mean that it is supported by the application.

### External system dependencies

The availability of some operations depends on supporting infrastructure systems.

Changes to external APIs, authentication mechanisms or authorization policies may affect application functionality independently of changes to the Python source code.

### Offline operation

Offline credential access provides limited operational continuity when Passbolt is unavailable.

It does not replace connectivity to target network devices or infrastructure systems required by individual operations.

### Configuration compatibility

The application depends on configuration files with expected structures, property names and data types.

Valid JSON syntax alone does not guarantee that a configuration file is compatible with the application.

## Logging and diagnostic information

Available application output, SecureCRT terminal output and log files should be reviewed when investigating operational issues.

Device provisioning activity is recorded in:

`Documents\SecureCRT\Logs\Provisioning_YYMMDD.log`

Diagnostic information may contain sensitive infrastructure information.

> [!WARNING]
> Logs, terminal output and diagnostic information must be reviewed for credentials, cryptographic material and sensitive configuration data before being shared.

## Reporting an issue

When reporting an application issue, provide sufficient information to reproduce and investigate the problem.

Where applicable, include:

| Information | Description |
|---|---|
| Application version | Version of the Cisco Provisioning Script. |
| Menu option | Number and name of the affected operation. |
| Date and time | When the issue occurred. |
| Expected behavior | What the operation was expected to perform. |
| Actual behavior | What occurred instead. |
| Error message | Relevant application or system error message. |
| Device model | Model of the affected network device. |
| Device software | Installed network operating system and version. |
| Connection type | Serial console, SSH or API. |
| Infrastructure system | External system associated with the issue. |
| Reproducibility | Whether the issue occurs consistently or intermittently. |
| Operational impact | Known changes, incomplete actions or service disruption. |
| Diagnostic information | Relevant and appropriately sanitized logs or terminal output. |

Do not include passwords, private keys, authentication tokens or other sensitive authentication information in issue reports.

## Documentation maintenance

Recurring issues, confirmed compatibility limitations and established workarounds should be documented on this page.

Troubleshooting guidance must be updated when application behavior, dependencies or supporting infrastructure systems change.

Resolved issues should be removed or updated when they are no longer applicable.

Known defects should be distinguished from intentional technical limitations and expected application behavior.

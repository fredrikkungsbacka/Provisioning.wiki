# Requirements

This section describes the technical and operational requirements for running the Cisco Provisioning Script.

Some requirements apply to the application as a whole, while others depend on the selected operation.

Refer to [Installation](Installation) for instructions on preparing and configuring a workstation.

## Operating system

The script is designed and maintained for the Microsoft Windows operating system.

The following requirements apply:

- A supported 64-bit Windows operating system.
- A valid Windows user profile.
- Access to the user's Documents directory.
- Access to the Network Team's shared document library through Microsoft OneDrive.
- Read and write permissions to the directories used by the script for local configuration, logging and temporary files.

Other operating systems are not currently supported.

## Required software

The following software components are required for normal operation.

| Component | Purpose |
|---|---|
| VanDyke SecureCRT | Script execution, terminal communication and session management. |
| Python | Application runtime and execution of operational functionality. |
| pip | Installation and maintenance of third-party Python packages. |
| GnuPG | Cryptographic operations associated with the Passbolt integration. |
| Microsoft OneDrive | Access to shared application files, configuration data and supporting resources. |

SecureCRT and Python must be installed as compatible 64-bit distributions.

SecureCRT must support Python scripting.

The designated installation packages and installation scripts maintained by the Network Team should be used to ensure compatibility with the operational environment.

## Python dependencies

The script relies on both the Python standard library and third-party Python packages.

Third-party dependencies are automatically verified, installed and maintained by the script.

The following requirements apply:

- Python must be accessible within the current user's operating environment.
- pip must be installed and functional.
- The user must have permission to install and update Python packages within the applicable Python environment.
- Internet connectivity to the configured Python package repositories must be available when dependencies need to be installed or updated.
- Certificate trust must be configured correctly to support secure package retrieval.

Manual installation of individual Python packages is normally not required.

Refer to [References](References) for documentation related to Python packages and development tools.

## Configuration files

The script requires access to shared and user-specific configuration files.

These files provide application settings, device model definitions, network configuration and environment-specific parameters.

The following requirements apply:

- Required configuration files must be accessible.
- Configuration files must contain valid JSON.
- Configuration data must be compatible with the application.
- Users must have appropriate permissions to read or modify configuration files, depending on their purpose.
- Sensitive information must be handled in accordance with applicable information security requirements.

Refer to [Configuration files](Configuration-files) for detailed descriptions of individual files.

## Credential management

Passbolt is used as the centralized credential management platform.

The following requirements apply to operations that depend on credentials managed through Passbolt:

- A valid Passbolt user account.
- Appropriate permissions to access required credential resources.
- A valid exported private key available to the script.
- Access to the required personal credential resources.
- Access to applicable shared credential resources.
- Ability to complete multi-factor authentication when required.

The following personal credential resources must be configured:

| Resource name | Purpose |
|---|---|
| `AD Admin` | Privileged Active Directory credentials. |
| `AD User` | Standard Active Directory credentials. |
| `ISE User` | Standard Cisco ISE credentials. |
| `ISE Admin` | Privileged Cisco ISE credentials. |

Credential resources must contain valid and current authentication information.

Offline credential access requires valid and accessible offline credential data.

Refer to [Installation](Installation) for instructions on configuring Passbolt and exporting the private key.

## Network connectivity

Network connectivity requirements depend on the selected operation.

| Destination | Purpose |
|---|---|
| Target network devices | SSH-based configuration, management and diagnostics. |
| Infrastructure systems | API communication, configuration, registration and information retrieval. |
| Passbolt | Authentication and credential retrieval. |
| Python package repositories | Dependency installation and maintenance. |
| Shared document library | Synchronization and retrieval of application files and configuration data. |
| Internal DNS services | Name resolution for infrastructure systems and network devices. |

Required network communication must be permitted by applicable firewall policies and access controls.

Certificate trust and name resolution must function correctly for the services being accessed.

Continuous internet connectivity is not necessarily required for all operations. However, dependency installation, dependency updates and access to externally hosted resources require connectivity to the relevant services.

Refer to [Integrations](Integrations) for information about individual infrastructure systems and their integration methods.

## Authentication and authorization

Users must have appropriate permissions for the operations they intend to perform.

Depending on the selected operation, this may include:

- Membership in the appropriate authorization groups.
- Access to target network devices.
- Permissions to execute administrative commands.
- Access to infrastructure system APIs.
- Permissions to create, modify or delete objects in external systems.
- Access to required credential resources.
- Permissions to read or modify application configuration files.

Privileged accounts must be used where elevated permissions are required.

The availability of individual menu options is determined by the application's authorization logic.

> [!IMPORTANT]
> Access to a menu option does not automatically grant the permissions required by the target device or external infrastructure system. Authorization must also be enforced by the respective system.

## Hardware requirements

### Serial console connectivity

A supported USB-to-serial adapter is required for operations that establish a physical serial console connection to a network device.

Adapters from the following manufacturers are supported:

| Manufacturer |
|---|
| ATEN |
| Cisco |
| FTDI |
| Prolific |
| Silicon Labs |

The following requirements apply:

- The appropriate device driver must be installed.
- Windows must recognize the adapter and assign a COM port.
- The adapter must be compatible with the target device's console interface.
- The adapter must be identifiable by the script for automated serial console operations.

Refer to [Installation](Installation) for driver installation instructions.

### Network connectivity

A functional network connection is required for SSH-based operations and communication with supporting infrastructure systems.

A USB-to-serial adapter is not required for operations that rely exclusively on network connectivity.

### Supported network devices

Automated device provisioning and configuration require a supported network device model.

Supported models and their characteristics are defined in the centralized device model configuration file.

Device-specific functionality may depend on the installed network operating system, available features and hardware capabilities.

## Operation-specific requirements

Additional requirements may apply depending on the selected operation.

| Operational area | Additional requirements |
|---|---|
| Device provisioning | Supported network device, serial console connectivity and access to relevant infrastructure systems. |
| Device management | Access to the target device and applicable infrastructure systems. |
| Interface and VLAN configuration | Access to the target device and relevant configuration data. |
| Endpoint management | Cisco ISE connectivity and appropriate API permissions. |
| Operational diagnostics | Access to the target device or relevant infrastructure systems. |
| Session management | Appropriate serial or network connectivity. |
| Bulk operations | Access to target devices and valid operation-specific input files. |
| Certificate management | Required cryptographic dependencies and applicable certificate or private key files. |
| Developer utilities | Appropriate developer permissions and operation-specific dependencies. |

Refer to [Menu options](Menu-options) for detailed descriptions of individual operations.

## Development environment

The following tools are recommended when developing or maintaining the script.

| Tool | Purpose |
|---|---|
| Pylint | Static code analysis and coding convention validation. |
| Mypy | Static type checking. |
| Bandit | Static security analysis. |
| Git | Source code version control and change management. |

These tools are not required for normal operational use of the script.

Development and maintenance activities must follow the principles described in [Development guidelines](Development-guidelines).

## Compatibility management

Compatibility must be maintained between the application, its dependencies and the supporting infrastructure systems.

Changes to the following components may affect application functionality:

- Windows operating system.
- SecureCRT.
- Python.
- Third-party Python packages.
- GnuPG.
- Infrastructure system APIs.
- Network device operating systems.
- Authentication and authorization mechanisms.
- Configuration file structures.

New software versions and changes to supporting infrastructure systems should be evaluated before being introduced into the operational environment.

Successful installation of a software component does not necessarily establish compatibility with the application.

Changes affecting compatibility should be validated through representative functional testing.

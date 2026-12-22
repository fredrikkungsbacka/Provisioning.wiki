# Configuration files

## Overview

The Cisco Provisioning Script uses external configuration files to separate application logic from user-specific settings, infrastructure configuration and device-specific characteristics.

This separation supports centralized administration, portability, maintainability and consistent operational behavior.

Configuration files use JavaScript Object Notation (JSON).

## Configuration inventory

The application uses six principal JSON configuration files.

| File | Purpose | Scope |
|---|---|---|
| `settings.json` | Application settings, infrastructure integrations and dependency definitions. | Shared |
| `models.json` | Network device model definitions and hardware characteristics. | Shared |
| `networks.json` | Network definitions used during device provisioning. | Shared |
| `groups.json` | Cisco ISE group definitions and associated identifiers. | Shared |
| `vlans.json` | Standardized VLAN identifiers and names. | Shared |
| `personalsettings.json` | User-specific application settings. | Personal |

Shared configuration files are maintained centrally and distributed through the Network Team's shared document library.

User-specific configuration is maintained locally and independently of shared configuration.

### File format and encoding

Configuration files are stored in JSON format and read using ISO-8859-1 (Latin-1) encoding.

Standard configuration files contain a top-level `Header` object with descriptive metadata. The application removes this object when loading the configuration into memory.

The application adds a runtime `status` property to indicate the result of the file-loading operation.

Header metadata, including version information where present, is informational and is not used to enforce configuration compatibility.

Successful loading does not imply full schema validation. Required properties and values must remain compatible with the application implementation.

## settings.json

The `settings.json` file contains centralized application settings and environment-specific configuration.

Its purpose is to allow operational parameters to be maintained without unnecessarily modifying the Python source code.

Configuration areas include:

- Infrastructure system connection settings.
- API endpoints and communication parameters.
- Authentication-related settings.
- Certificate trust configuration.
- Passbolt integration settings.
- Python dependency definitions.
- Application-wide operational parameters.

#### Python package management

Required Python packages are defined by user group membership in `usergroups.groups`.

The application combines the package requirements of the user's groups, normalizes package names, validates their format and identifies missing dependencies.

Missing packages are installed during application initialization.

The `upgrade_interval` property defines the interval in days after which an upgrade of managed packages may be offered. Scheduled package upgrades require user confirmation.

### Python dependencies

Required third-party Python packages are defined centrally in `settings.json`.

Package definitions are organized according to applicable functional areas and user requirements.

The application uses these definitions when verifying, installing and updating Python dependencies.

Changes to dependency definitions may affect the application independently of changes to `provisioning.py`.

Refer to [Requirements](Requirements) and [Release management](Release-management).

### Infrastructure settings

Infrastructure-specific connection parameters should be maintained in `settings.json` rather than embedded directly in operational functions.

Changes to connection parameters must consider the affected integration, authentication requirements and certificate trust configuration.

Refer to [Integrations](Integrations).

## models.json

The `models.json` file contains centralized definitions of network device models and their associated technical characteristics.

Model definitions provide information used by model-dependent application functionality.

Configuration areas include:

- Device model identifiers.
- Target firmware versions and software images.
- Software installation characteristics.
- Access interface definitions.
- Trunk interface definitions.
- Network module definitions.
- Conventional stacking capabilities.
- Horizontal stacking capabilities.
- Other model-specific operational characteristics.

The application uses these definitions to adapt standardized operational workflows to different hardware platforms.

The file is the authoritative source of configured device models.

A model being defined in `models.json` does not independently establish that every application operation has been validated for that model.

Refer to [Supported devices](Supported-devices) for model detection, firmware management and procedures for introducing new device models.

### networks.json

Defines network-specific configuration profiles.

The management VLAN identifier is used as the primary key for selecting the applicable network profile.

Network profiles determine environment-specific configuration behavior, including authentication, voice and quarantine VLAN settings.

For operations on existing devices, the application detects the management VLAN and retrieves the corresponding network profile.

Operations requiring a network profile are aborted if the detected management VLAN is not defined.

Network definitions must remain consistent with the VLAN definitions in `vlans.json`.

## groups.json

The `groups.json` file contains Cisco ISE group definitions and associated identifiers used by application functionality.

Centralized group definitions allow the application to reference infrastructure objects without embedding individual identifiers directly in the Python source code.

The file supports functionality involving endpoint management, group selection and associated operational workflows.

Group names and identifiers must correspond to the intended objects in Cisco ISE.

Changes to group definitions should be validated against the current Cisco ISE configuration.

Menu option 100 provides functionality supporting the identification of relevant Cisco ISE group and profile identifiers.

Refer to [Menu options](Menu-options) and [Integrations](Integrations).

### vlans.json

Defines standardized VLAN identifiers, names and associated configuration properties.

VLAN definitions may include additional properties controlling device tracking, port security, DHCP snooping and eligibility for external access port configurations.

The application uses these definitions when creating VLANs and applying interface configurations.

VLAN names are assigned where they do not conflict with names already configured on the device.

A `profile` value of `false` prevents the VLAN from being selected for external access port configurations.

Changes to VLAN definitions may affect both network connectivity and security behavior.

### personalsettings.json

Stores persistent, user-specific application settings.

The file is created and maintained by the application and does not normally require manual editing.

| Property | Purpose |
| --- | --- |
| `lastrun.update` | Date of the last successful Python package upgrade. |
| `passbolt.user_id` | Authenticated Passbolt user UUID. |
| `passbolt.fingerprint` | OpenPGP fingerprint of the authenticated Passbolt user. |

The Passbolt identity is saved after successful authentication and MFA verification.

The file does not store passwords, private keys or authentication tokens.

If the file is missing, the application initializes an empty personal configuration and recreates the required settings as needed.

Personal settings must not be included in the shared application distribution.

## Configuration architecture

The configuration architecture separates different categories of information according to their responsibilities.

| Information | Authoritative source |
|---|---|
| Application implementation | `provisioning.py` |
| Application and integration settings | `settings.json` |
| Managed Python dependencies | `settings.json` |
| Device model characteristics | `models.json` |
| Target device firmware | `models.json` |
| Network definitions | `networks.json` |
| Cisco ISE group definitions | `groups.json` |
| Standardized VLAN definitions | `vlans.json` |
| User-specific settings | `personalsettings.json` |
| Authentication credentials | Passbolt |

Information should not be duplicated across configuration files or embedded directly in application logic when an authoritative configuration source already exists.

Refer to [Architecture](Architecture).

## Configuration management

Shared configuration files are maintained centrally and distributed through the established operational distribution location.

Configuration changes may be introduced independently of application source code releases, provided compatibility is maintained.

### Configuration changes

Before introducing a configuration change:

1. Identify the affected configuration file and properties.
2. Identify dependent application functionality.
3. Verify the intended values against applicable infrastructure systems.
4. Validate JSON syntax and application compatibility.
5. Perform representative functional testing.
6. Distribute the updated configuration.
7. Document significant changes where applicable.

Changes affecting required properties, data types or configuration structures must be coordinated with the corresponding application implementation.

### Configuration compatibility

Valid JSON syntax does not independently establish application compatibility.

The application also depends on expected property names, data types, identifiers and relationships between configuration values.

Configuration files must remain compatible with the intended application version.

Refer to [Release management](Release-management) for coordinated distribution and compatibility management.

## Configuration validation

JSON syntax can be validated using Python's standard library.

For example:

```cmd
python -m json.tool settings.json
```

The same command can be used with other JSON configuration files.

Successful execution verifies that the file contains valid JSON syntax.

It does not verify:

- Required application properties.
- Expected application-specific data types.
- Valid infrastructure identifiers.
- Correct operational values.
- Compatibility with the application implementation.

Configuration changes therefore require appropriate functional validation.

Refer to [Testing and validation](Testing-and-validation).

## Supporting files

In addition to the principal JSON configuration files, the application may use supporting files for installation, authentication and individual operational workflows.

| File category | Purpose |
|---|---|
| Certificate trust files | Verification of applicable infrastructure services. |
| Passbolt private key | Cryptographic authentication against Passbolt. |
| Offline credential exports | Limited credential availability when Passbolt is unavailable. |
| Spreadsheet files | Operational input or supporting asset information. |
| Device lists | Target selection for applicable bulk operations. |
| Command files | CLI commands used by applicable bulk operations. |
| Log files | Operational records and troubleshooting information. |
| Certificate files | Certificate management input and output. |
| Private keys and PFX files | Cryptographic material generated or processed by certificate management operations. |

These files are not ordinary application configuration files and may have different storage, distribution and protection requirements.

Refer to [Installation](Installation), [Menu options](Menu-options) and [Credential management](Credential-management).

## Information security

Configuration files may contain sensitive infrastructure information even when they do not contain authentication secrets.

Access to shared and personal configuration files must be appropriately controlled.

Passwords, private keys, authentication tokens and other authentication secrets must not be embedded in ordinary application configuration files.

Configuration files must be reviewed before being included in externally accessible repositories, documentation or diagnostic information.

Refer to [Information security](Information-security).

## Backup and recovery

Shared configuration files and application source code should remain recoverable as compatible sets.

User-specific configuration must be considered separately when recovering an individual workstation.

OneDrive synchronization must not be considered an independent backup mechanism.

Refer to [Backup and recovery](Backup-and-recovery) for backup and restoration procedures.

## Documentation maintenance

This page describes the purpose, ownership and responsibilities of application configuration files.

The current application implementation remains authoritative for required configuration properties, data types and processing behavior.

Configuration documentation must be updated when significant structural or functional changes are introduced.

Environment-specific values and sensitive infrastructure information should not be duplicated in the Wiki.

## Related documentation

- [Architecture](Architecture)
- [Requirements](Requirements)
- [Installation](Installation)
- [Integrations](Integrations)
- [Credential management](Credential-management)
- [Supported devices](Supported-devices)
- [Testing and validation](Testing-and-validation)
- [Release management](Release-management)
- [Backup and recovery](Backup-and-recovery)
- [Information security](Information-security)
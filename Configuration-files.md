# Configuration files

The Cisco Provisioning Script uses external configuration files to separate application logic from user-specific settings, environment-specific configuration and technical definitions.

This separation allows the application to be adapted to changes in the operational environment without requiring modifications to the Python source code.

All configuration files use the JSON format.

## Configuration overview

| File | Purpose | Scope | Location |
|---|---|---|---|
| `personalsettings.json` | User-specific settings and preferences. | User | Local workstation |
| `settings.json` | Application and environment-specific settings. | Shared | Script directory |
| `models.json` | Supported network device models and their characteristics. | Shared | Script directory |
| `networks.json` | Network definitions and network-specific configuration. | Shared | Script directory |
| `groups.json` | Cisco ISE group definitions and associated menu options. | Shared | Script directory |
| `vlans.json` | Standardized VLAN definitions and naming. | Shared | Script directory |

Shared configuration files are maintained centrally and distributed together with the application through the Network Team's shared document library.

## User-specific configuration

### personalsettings.json

Contains settings specific to the individual user and their local application environment.

**Purpose**

- Maintain user-specific application settings.
- Preserve individual preferences between script executions.
- Separate personal settings from shared application configuration.

**Location**

Stored locally on the user's workstation.

**Maintenance considerations**

- Settings are specific to the individual user.
- The file must not be included in the shared application distribution.
- Changes must not affect other users of the application.
- User-specific information must be handled in accordance with applicable information security requirements.

## Environment-specific configuration

### settings.json

Contains application settings and configuration specific to the environment in which the script operates.

**Purpose**

- Define application-wide settings.
- Maintain environment-specific parameters.
- Configure supporting infrastructure systems and integrations.
- Define Python package dependencies and maintenance settings.
- Separate organization-specific configuration from the Python source code.

**Location**

Stored in the script directory.

**Maintenance considerations**

Changes to this file may affect multiple operations and infrastructure system integrations.

Configuration changes must be evaluated against the current application version and the operational environment before being distributed.

Environment-specific settings must not be embedded directly in the Python source code when they can be maintained through this file.

## Technical definitions

### models.json

Contains definitions and characteristics of supported network device models.

**Purpose**

- Identify supported network device models.
- Maintain model-specific characteristics.
- Accommodate hardware-specific differences.
- Support standardized device provisioning and configuration.
- Reduce the need for model-specific logic within the Python source code.

**Location**

Stored in the script directory.

**Maintenance considerations**

New device models and changes to existing model definitions must be validated through representative functional testing.

Particular attention should be given to differences in hardware capabilities, interface configuration, software compatibility and device-specific behavior.

Changes to model definitions may affect multiple operational workflows.

### networks.json

Contains network definitions and network-specific configuration used when managing and provisioning client network switches.

**Purpose**

- Maintain centralized network definitions.
- Provide network-specific configuration parameters.
- Support standardized device provisioning.
- Ensure consistent application of network configuration across supported devices.

**Location**

Stored in the script directory.

**Maintenance considerations**

The configuration must reflect the current network architecture and applicable network design principles.

Changes should be coordinated with corresponding changes to the operational network environment.

Incorrect network definitions may result in invalid device configuration or loss of network connectivity.

### groups.json

Contains Cisco Identity Services Engine (ISE) group definitions, associated identifiers and menu options.

**Purpose**

- Maintain centralized definitions of Cisco ISE groups.
- Associate group names with their corresponding internal identifiers.
- Provide standardized options for endpoint management.
- Reduce the need to manually retrieve or enter Cisco ISE identifiers.

**Location**

Stored in the script directory.

**Maintenance considerations**

Group definitions and identifiers must correspond to the current Cisco ISE environment.

Changes to group names, identifiers or endpoint management policies may require corresponding updates to this file.

Menu option 100 can be used to retrieve internal identifiers associated with existing endpoints.

Refer to [Menu options](Menu-options) for additional information.

### vlans.json

Contains centralized VLAN definitions and standardized VLAN names.

**Purpose**

- Maintain consistent VLAN naming across the network infrastructure.
- Provide centralized VLAN definitions for automated configuration.
- Reduce manual entry of VLAN names.
- Support standardized VLAN management across network devices.

**Location**

Stored in the script directory.

**Maintenance considerations**

VLAN definitions must reflect the current operational network environment.

New VLANs and changes to existing VLAN names should be maintained centrally to ensure consistent configuration across network devices.

Menu option 16 uses this file when creating or updating VLANs on a connected switch.

Refer to [Menu options](Menu-options) for additional information.

## Configuration management

### File format

All configuration files must contain valid JSON and comply with the structure expected by the application.

The following principles apply:

- Preserve existing property names and data types unless corresponding application changes are implemented.
- Use consistent naming conventions and formatting.
- Maintain valid JSON syntax.
- Avoid duplicate property names.
- Do not introduce unsupported configuration properties without evaluating their intended behavior.
- Ensure that required properties and values are present.

JSON does not support comments. Explanations of configuration properties and technical decisions should therefore be maintained in the documentation.

### Configuration changes

Changes to shared configuration files must be evaluated in the context of the application and the operational environment.

Before distributing configuration changes:

1. Verify that the JSON syntax is valid.
2. Verify that property names and data types are correct.
3. Evaluate dependencies between configuration files.
4. Evaluate compatibility with the current application version.
5. Perform functional testing of affected operations.
6. Ensure that the previous configuration can be restored if required.
7. Update the relevant documentation.

Successful JSON syntax validation does not necessarily establish that the configuration is operationally correct.

### Configuration compatibility

Configuration files and the Python source code must remain compatible.

Changes to configuration structures, property names or data types may require corresponding changes to the application.

Where practical, changes should preserve compatibility with existing configurations.

Application updates that introduce incompatible configuration changes should include updated configuration files and appropriate migration instructions.

### Version management

Shared configuration files should be maintained under version control in an approved environment.

Version management should provide:

- Traceability of configuration changes.
- Identification of changes between revisions.
- Recovery of previous configuration versions.
- Coordination between application and configuration updates.

User-specific configuration files must be managed separately from shared configuration files.

## Information security

Configuration files may contain information about the municipality's network infrastructure, supporting systems and operational environment.

The following principles apply:

- Access to configuration files must be restricted to authorized personnel.
- Modification permissions must be limited to personnel responsible for maintaining the configuration.
- Credentials and private cryptographic keys must not be embedded in shared configuration files.
- Environment-specific configuration must not be included in externally distributed application components without prior authorization.
- Configuration files must not be uploaded to unauthorized repositories or external services.
- Backup copies must be protected according to the sensitivity of their contents.

> [!IMPORTANT]
> Separating configuration from the Python source code improves portability and maintainability, but does not automatically make either component suitable for external distribution.

Refer to [Copyright and terms of use](Copyright-and-terms-of-use) for applicable restrictions.

## Related files

The application also uses files that are not considered configuration files.

| File category | Purpose |
|---|---|
| Asset information | Provides asset data exported from the asset management system. |
| Log files | Records operational activity and supports troubleshooting. |
| Private key files | Supports authentication and cryptographic operations. |
| Offline credential files | Supports credential access when Passbolt is unavailable. |
| Operation-specific input files | Provides input for individual operations, including bulk configuration. |
| Generated output files | Contains information or cryptographic material generated by individual operations. |

These files have different lifecycle, access control, retention and backup requirements and must be managed according to their respective purpose.

## Documentation maintenance

This documentation must be updated whenever changes are introduced to:

- Configuration file names or locations.
- Configuration file structures.
- Required or optional configuration properties.
- Dependencies between configuration files.
- Configuration validation mechanisms.
- Information security requirements.
- Application behavior affected by configuration changes.

Configuration documentation should reflect the actual behavior of the application rather than its intended or historical behavior.

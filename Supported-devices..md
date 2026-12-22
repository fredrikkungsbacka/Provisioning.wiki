# Supported devices

## Overview

The Cisco Provisioning Script is designed to support standardized provisioning, configuration, firmware management and operational maintenance of Cisco network devices.

Device support is based on a combination of centralized model definitions, reusable application functionality and model-specific configuration behavior.

The application architecture is designed to accommodate differences between device families, hardware configurations, network operating systems and supported capabilities without unnecessarily duplicating application logic.

## Device support principles

The following principles apply to device support:

- Device models should be defined centrally.
- Hardware-specific characteristics should be maintained separately from application logic where practical.
- Common functionality should be reused across device families.
- Model-specific behavior should be introduced only where required.
- Device capabilities should determine applicable configuration behavior.
- Unsupported devices must not be assumed to be compatible.
- New device support must be validated before operational use.
- Existing device support should be preserved where practical.
- Firmware compatibility must be considered independently of hardware compatibility.

## Supported device inventory

The authoritative source of supported device model definitions is `models.json`.

This file contains model identifiers and associated technical characteristics used by the application.

A separate manually maintained list of individual device models is intentionally avoided in this documentation to reduce duplication and prevent inconsistencies.

Refer to the current operational version of `models.json` for configured device models.

> [!IMPORTANT]
> The presence of a device model in `models.json` does not independently establish that every application operation has been validated for that model.

Device support must also consider the applicable network operating system, hardware configuration and intended operational functionality.

## Device compatibility

Device compatibility consists of multiple independent areas.

| Compatibility area | Description |
|---|---|
| Model identification | Ability to identify the connected device. |
| Hardware compatibility | Support for the device's physical characteristics. |
| Operating system compatibility | Compatibility with Cisco IOS or Cisco IOS XE behavior. |
| Firmware compatibility | Support for the configured software image and installation procedure. |
| Interface compatibility | Support for interface naming, types and configuration. |
| Feature compatibility | Availability of functionality required by operational workflows. |
| Stack compatibility | Support for applicable stack configurations. |
| Module compatibility | Support for installed network modules. |
| Integration compatibility | Support for registration and management through external infrastructure systems. |
| Operational compatibility | Successful execution of the intended application operations. |

Successful model identification is only one part of establishing device compatibility.

## Device model definitions

Model-specific characteristics are maintained in `models.json`.

The model definitions provide information used by operational functions to determine appropriate device behavior.

### Configuration areas

The following configuration areas are particularly relevant.

| Configuration area | Purpose |
|---|---|
| Model identifier | Identification of the connected device. |
| Firmware | Target software image and installation characteristics. |
| Access interfaces | Identification and configuration of access ports. |
| Trunk interfaces | Identification and configuration of trunk ports. |
| Network modules | Identification of supported modular interfaces. |
| Stacking | Handling of supported stack configurations. |
| Hardware capabilities | Model-specific characteristics affecting configuration behavior. |

The exact configuration structure must remain compatible with the application implementation.

Refer to [Configuration files](Configuration-files).

### Model identification

Individual device definitions are associated with model identifiers reported by the network device.

Model identifiers must be sufficiently specific to distinguish between hardware variants requiring different configuration behavior.

Particular consideration should be given to devices with similar product identifiers but different:

- Interface quantities.
- Interface types.
- Uplink capabilities.
- Power over Ethernet capabilities.
- Stacking capabilities.
- Firmware requirements.
- Hardware characteristics.

Model identifiers must not introduce ambiguous matching behavior.

## Automatic device detection

The application identifies connected devices through their command-line interface.

The `get_model()` function is responsible for retrieving model information and matching the result against the centralized model definitions.

### Detection procedure

The model detection process includes the following activities:

1. Read the model configuration file.
2. Retrieve model information from the connected device.
3. Compare the reported model information against configured model identifiers.
4. Identify the corresponding model definition.
5. Prepare model-specific runtime configuration.
6. Return the detected model and operation status.

The application may repeat model detection to accommodate incomplete terminal output.

### Detection results

| Status | Description |
|---|---|
| `success` | A matching model definition was identified. |
| `nomatch` | No matching model definition was identified. |
| `error` | The model configuration could not be processed successfully. |

Operational functions use the returned model information to determine applicable configuration behavior.

### Unknown devices

An unknown device must not automatically be treated as equivalent to another supported model.

Model-dependent operations should terminate when the connected device cannot be identified reliably.

Before introducing a new model definition, the device's actual hardware and software characteristics must be established.

## Network operating systems

The application supports device functionality based on Cisco IOS and Cisco IOS XE.

Differences between these operating systems may affect:

- Command syntax.
- Command output.
- Firmware installation.
- Boot configuration.
- File system behavior.
- Authentication configuration.
- Interface configuration.
- Feature availability.
- Terminal synchronization.
- Configuration persistence.

Operational functions should account for relevant differences rather than assume identical behavior across operating systems.

### Software version detection

The application retrieves running software version information from the connected device.

The `get_version()` function is used to retrieve and normalize Cisco IOS or Cisco IOS XE version information.

Software version information may be used to determine applicable configuration behavior and firmware requirements.

### Version comparison

Software versions must not be interpreted as ordinary decimal numbers.

For example, version `17.15` represents a later major/minor release than version `17.9`.

Relevant version components are converted into numerical values to support appropriate comparisons.

Version comparisons must reflect the actual version components required by the intended operation.

## Firmware management

Firmware requirements are maintained as part of the centralized device model definitions.

This allows target firmware information to be maintained independently of the Python source code where practical.

### Firmware configuration

Firmware-related model information may include:

- Target software version.
- Software image filename.
- Operating system family.
- Required free storage space.
- Installation characteristics.
- Image verification information.
- Model-specific installation requirements.

Firmware configuration must correspond to the intended hardware platform.

### Firmware installation

The application uses model-dependent firmware installation procedures.

The `device_upgrade()` function handles firmware installation activities based on the applicable device characteristics.

Depending on the device and operational workflow, firmware installation may involve:

- Verification of the running software version.
- Verification of available storage space.
- Removal of obsolete firmware files.
- Preparation of temporary network connectivity.
- Transfer of the target software image.
- Verification of the transferred image.
- Modification of boot configuration.
- Execution of platform-specific installation commands.
- Configuration persistence.
- Device reload.

Firmware installation procedures may differ between Cisco IOS and Cisco IOS XE devices.

### Firmware selection

Target firmware versions should be selected according to applicable operational and security requirements.

Selection should consider:

- Hardware compatibility.
- Vendor support status.
- Security vulnerabilities.
- Software stability.
- Required functionality.
- Known software defects.
- Infrastructure integration compatibility.
- Upgrade path requirements.
- Operational experience.

The latest available software version is not necessarily the most appropriate operational target.

### Firmware validation

Changes to target firmware definitions should be validated before operational distribution.

Validation should consider:

- Image availability.
- Image integrity.
- Hardware compatibility.
- Storage requirements.
- Supported upgrade paths.
- Installation behavior.
- Boot configuration.
- Device reload behavior.
- Successful startup.
- Configuration compatibility.
- Management connectivity.
- Required operational functionality.

> [!WARNING]
> Firmware installation may remove files from device storage, modify boot configuration and initiate a device reload. Appropriate recovery capabilities must be available before introducing unvalidated firmware configurations.

Refer to [Menu options](Menu-options) and [Testing and validation](Testing-and-validation).

## Interface management

Device models may have different physical interface configurations.

The application uses model definitions to determine appropriate interface naming and configuration behavior.

### Access interfaces

Access interface definitions identify physical interfaces intended for standard access connectivity.

Model-specific access interface information may be used to:

- Identify applicable interface ranges.
- Generate standard access port configuration.
- Provide interface input examples.
- Apply network access control configuration.
- Identify interfaces during provisioning.

Access interface definitions must correspond to the actual hardware configuration.

### Trunk interfaces

Trunk interface definitions identify interfaces intended for network infrastructure connectivity.

Depending on the model, trunk interfaces may consist of:

- Dedicated uplink interfaces.
- Fixed optical interfaces.
- Fixed copper interfaces.
- Multigigabit interfaces.
- Interfaces provided by network modules.

Trunk interface definitions must reflect the intended operational use of the device.

### Interface naming

Cisco devices may use different interface naming conventions depending on hardware characteristics and supported interface speeds.

Examples include:

| Interface type | Common abbreviation |
|---|---|
| FastEthernet | `Fa` |
| GigabitEthernet | `Gi` |
| TwoGigabitEthernet | `Tw` |
| FiveGigabitEthernet | `Fi` |
| TenGigabitEthernet | `Te` |
| TwentyFiveGigE | `Twe` |
| FortyGigabitEthernet | `Fo` |
| HundredGigE | `Hu` |

These examples illustrate possible interface naming conventions and do not constitute a complete list of supported interface types.

Interface numbering may also differ between standalone devices, stack members and modular hardware platforms.

The application must use interface identifiers appropriate to the connected device.

### Interface ranges

Model definitions may contain interface ranges used during standardized provisioning.

Interface range definitions must account for:

- Interface type.
- Starting interface identifier.
- Ending interface identifier.
- Stack member numbering.
- Physical port availability.
- Hardware-specific numbering conventions.

Incorrect interface definitions may result in incomplete configuration or unintended modification of device interfaces.

## Modular hardware

Some supported devices provide additional interfaces through replaceable network modules.

Module compatibility must be considered separately from the base device model.

### Module detection

The application may retrieve device inventory information to identify installed network modules.

Configured module identifiers are compared against the device inventory.

Where a supported module is detected, the corresponding interface definitions may be used during provisioning.

### Module compatibility

Module support should consider:

- Module product identifier.
- Supported interface types.
- Interface quantities.
- Interface numbering.
- Supported speeds.
- Compatibility with the base device.
- Network operating system requirements.
- Intended operational use.

Support for a base device model does not automatically establish support for every compatible network module.

New network module definitions should be validated using representative hardware.

## Stack management

Stack-capable devices introduce additional hardware and configuration considerations.

The application uses model-specific information and device-reported stack status to determine applicable interface configuration.

The `get_stack()` function supports the preparation of interface definitions for applicable standalone and stacked devices.

### Stack compatibility

Stack-related compatibility should consider:

- Stack member identification.
- Stack member numbering.
- Supported stack sizes.
- Hardware compatibility between members.
- Interface numbering.
- Stack member status.
- Software compatibility.
- Stack-specific configuration behavior.

### Horizontal stacking

Horizontal stacking may require different handling from conventional hardware stacking.

Model definitions include information used to identify devices with applicable horizontal stacking capabilities.

The presence of stacking capabilities does not establish that every stack topology is supported by every provisioning operation.

Active stack configurations may introduce additional operational restrictions.

### Stack validation

New stack-related functionality should be validated using representative configurations.

Testing should consider:

- Standalone operation.
- Multiple stack members.
- Non-default member numbering.
- Interface range generation.
- Missing or unavailable stack members.
- Supported hardware combinations.
- Configuration persistence.
- Firmware management.

Incorrect stack assumptions may result in configuration being applied to unintended interfaces or stack members.

## Device capabilities

Device models may provide different hardware and software capabilities.

Model-dependent configuration should be based on explicitly identified capabilities where practical.

Relevant capability areas may include:

- Power over Ethernet.
- Interface speed.
- Network access control.
- Authentication mechanisms.
- Stacking.
- Modular uplinks.
- Management interfaces.
- Security functionality.
- Monitoring functionality.
- Firmware installation mechanisms.

The presence of a capability in a device model does not necessarily establish that the capability is available in every software release or license configuration.

Capability-dependent functionality should be validated against the actual device environment.

## Operation-specific support

Not all application operations have the same device compatibility requirements.

| Operation | Primary compatibility considerations |
|---|---|
| Factory default | Reset procedure, file system and startup configuration behavior. |
| Device provisioning | Model definitions, firmware, interfaces and required features. |
| Firmware upgrade | Hardware platform, software image and installation procedure. |
| Access port configuration | Interface naming and supported access control functionality. |
| Trunk port configuration | Interface capabilities and VLAN configuration. |
| VLAN management | Supported VLAN configuration behavior. |
| Interface diagnostics | Command availability and output format. |
| Authentication diagnostics | Supported authentication mechanisms and session information. |
| Bulk operations | Compatibility of the supplied commands with each target device. |
| Infrastructure registration | Device identification and external system compatibility. |
| Session management | Connectivity and SecureCRT compatibility. |

Operations that do not directly interact with a network device may have no specific device model requirements.

Refer to [Menu options](Menu-options).

## Device support lifecycle

Device support should be maintained throughout the operational lifecycle of the device.

The following lifecycle stages may be used to describe device support.

| Stage | Description |
|---|---|
| Planned | Support is being considered but has not been implemented. |
| Development | Model definitions or application functionality are being prepared. |
| Validation | Representative hardware and operational functionality are being tested. |
| Operational | Required functionality has been validated for operational use. |
| Limited | Support is retained with documented operational restrictions. |
| Deprecated | Support remains available but is intended to be removed. |
| Removed | The model is no longer supported by the application. |

These stages represent a recommended maintenance model and do not necessarily correspond to properties stored in `models.json`.

### Legacy devices

Support for older devices may be retained where operational requirements justify continued compatibility.

Legacy device support should consider:

- Vendor support status.
- Availability of security updates.
- Availability of firmware images.
- Hardware replacement plans.
- Compatibility with current security requirements.
- Maintenance effort.
- Operational dependencies.

Application compatibility does not establish that a device remains suitable for continued operational use.

### Removal of device support

Device support may be removed when:

- The device is no longer operationally required.
- Vendor support has ended.
- Required security functionality is unavailable.
- Firmware is no longer maintained.
- Compatibility cannot be maintained reasonably.
- Continued support introduces disproportionate development complexity.

Removal of operational device support should be documented in the changelog.

Refer to [Release management](Release-management).

## Adding support for new devices

New device support should follow a controlled implementation and validation process.

The preferred approach is to reuse existing application functionality and introduce model-specific configuration only where required.

### 1. Identify the device

Establish the exact device characteristics.

Relevant information includes:

- Manufacturer.
- Product identifier.
- Device family.
- Hardware variant.
- Network operating system.
- Running software version.
- Physical interface configuration.
- Uplink configuration.
- Network modules.
- Stacking capabilities.
- Required operational features.

Device information may be retrieved using applicable Cisco CLI commands, including:

```text
show version
show inventory
show interfaces status
show ip interface brief
show boot
dir flash:
```

Stack-capable devices may provide additional information through commands such as:

```text
show switch
```

Command availability may differ between platforms and software versions.

### 2. Evaluate existing model definitions

Identify an existing supported model with comparable characteristics.

Evaluate similarities and differences in:

- Operating system.
- Firmware installation.
- Interface configuration.
- Network modules.
- Stacking.
- Authentication functionality.
- Security functionality.
- Required configuration commands.

Existing model definitions may provide a suitable starting point but must not be copied without reviewing hardware-specific differences.

### 3. Prepare the model definition

Create or update the relevant definition in `models.json`.

Verify:

- Model identifier.
- Firmware configuration.
- Interface definitions.
- Network module definitions.
- Stack characteristics.
- Applicable hardware capabilities.
- Compatibility with the application configuration structure.

The model identifier must not conflict with existing definitions.

### 4. Evaluate application changes

Determine whether the new device can be supported through configuration changes alone.

Application changes may be required when the device introduces:

- New command syntax.
- Different command output.
- New interface naming conventions.
- Different firmware installation procedures.
- New hardware capabilities.
- Different authentication configuration.
- New operational limitations.

Model-specific code should be minimized where existing functionality can be reused safely.

### 5. Perform initial validation

Verify basic compatibility using a controlled test environment.

Initial validation should include:

- Device connectivity.
- Successful model detection.
- Software version detection.
- Hardware inventory retrieval.
- Interface identification.
- Applicable stack detection.
- Applicable network module detection.
- Basic command execution.

Read-only operations should be validated before configuration-changing operations are introduced.

### 6. Perform operational validation

Validate the operations intended to be supported for the new device.

Depending on the intended scope, validation may include:

- Factory default.
- Complete device provisioning.
- Firmware installation.
- Access port configuration.
- Trunk port configuration.
- VLAN configuration.
- Authentication configuration.
- Management connectivity.
- Infrastructure system registration.
- Monitoring.
- Configuration persistence.
- Device reload.
- Recovery procedures.

Testing should be performed using representative hardware and software.

### 7. Perform regression testing

Changes introduced to support a new device may affect existing device models.

Regression testing should consider shared functionality associated with:

- Device identification.
- Firmware management.
- Interface configuration.
- Stack management.
- Network module detection.
- Authentication.
- Terminal communication.
- Infrastructure integrations.

Existing supported devices should remain operational following the introduction of new model support.

### 8. Prepare operational distribution

Before operational distribution:

- Finalize the model definition.
- Validate configuration compatibility.
- Complete applicable testing.
- Document known limitations.
- Update the changelog.
- Update relevant documentation.
- Distribute compatible application and configuration files.

Refer to [Release management](Release-management).

## Device support validation

Device support should be validated against the intended operational functionality rather than established solely through successful model detection.

### Validation matrix

The following matrix may be used when introducing or modifying device support.

| Validation area | Expected result |
|---|---|
| Model detection | Correct model definition identified. |
| Software detection | Running software version identified correctly. |
| Inventory | Relevant hardware information retrieved. |
| Access interfaces | Correct interface ranges identified. |
| Trunk interfaces | Correct uplink interfaces identified. |
| Network modules | Supported installed modules identified. |
| Stack handling | Correct stack member interfaces identified. |
| Firmware management | Correct image and installation procedure used. |
| Provisioning | Intended standardized configuration applied. |
| Authentication | Required authentication functionality operational. |
| Management connectivity | Device remains accessible through intended management interfaces. |
| Infrastructure integration | Required external system records created or updated correctly. |
| Configuration persistence | Required configuration retained following reload. |
| Error handling | Unsupported or unsuccessful operations handled appropriately. |
| Recovery | Applicable recovery procedures available and validated. |

The required validation scope depends on the device's intended operational use.

### Hardware variants

Validation of one device model does not necessarily establish compatibility with every hardware variant within the same product family.

Representative validation should consider differences in:

- Port quantities.
- Port speeds.
- Uplink modules.
- Power over Ethernet capabilities.
- Stack configurations.
- Software releases.
- Hardware revisions.

Where equivalent behavior can be established, existing validation results may be reused with appropriate justification.

Refer to [Testing and validation](Testing-and-validation).

## Troubleshooting device compatibility

Device compatibility issues may originate from hardware differences, configuration errors or unexpected software behavior.

| Symptom | Possible cause |
|---|---|
| Unknown device | Missing model definition or unmatched model identifier. |
| Incorrect model detected | Ambiguous model identifiers or unexpected CLI output. |
| Incorrect interface ranges | Invalid model definition or unsupported hardware configuration. |
| Missing uplink interfaces | Unsupported or incorrectly identified network module. |
| Firmware installation failure | Incorrect image, insufficient storage or incompatible installation procedure. |
| Unexpected CLI errors | Unsupported command or software version difference. |
| Stack configuration failure | Unsupported stack topology or incorrect member identification. |
| Incomplete provisioning | Missing capabilities, incompatible commands or unexpected terminal behavior. |
| Management connectivity failure | Incorrect interface, VLAN or network configuration. |

Compatibility issues should be investigated using the actual device characteristics and current application configuration.

A model definition should not be modified solely to suppress an error without establishing the underlying cause.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

## Device support checklist

The following checklist should be adapted to the intended device functionality.

### Device identification

- [ ] Exact product identifier established.
- [ ] Hardware characteristics documented.
- [ ] Network operating system identified.
- [ ] Software version identified.
- [ ] Existing model definitions evaluated.
- [ ] Model identifier uniqueness verified.

### Configuration

- [ ] Model definition prepared.
- [ ] Firmware configuration verified.
- [ ] Access interface definitions verified.
- [ ] Trunk interface definitions verified.
- [ ] Network module definitions verified where applicable.
- [ ] Stack characteristics verified where applicable.
- [ ] Required device capabilities evaluated.

### Validation

- [ ] Model detection verified.
- [ ] Software version detection verified.
- [ ] Interface identification verified.
- [ ] Applicable read-only operations tested.
- [ ] Applicable configuration operations tested.
- [ ] Firmware management tested where applicable.
- [ ] Management connectivity verified.
- [ ] Infrastructure integrations verified.
- [ ] Configuration persistence verified.
- [ ] Relevant regression testing completed.
- [ ] Recovery capabilities evaluated.

### Documentation and release

- [ ] Known limitations documented.
- [ ] Changelog updated.
- [ ] Relevant documentation updated.
- [ ] Application and configuration compatibility verified.
- [ ] Operational distribution completed.

## Documentation maintenance

Device support documentation should remain consistent with the current application implementation and model configuration.

Changes affecting device support should be reflected in the appropriate information source.

| Information | Authoritative source |
|---|---|
| Configured device models | `models.json` |
| Model-specific characteristics | `models.json` |
| Implementation behavior | Python source code |
| Historical support changes | `CHANGELOG.md` |
| Operational procedures | GitHub Wiki |
| Known defects | Issue management documentation |
| Validation results | Applicable test documentation |

Documentation should avoid unnecessary duplication of model-specific information already maintained in centralized configuration files.

## Related documentation

| Page | Description |
|---|---|
| [Architecture](Architecture) | Model abstraction and application architecture. |
| [Configuration files](Configuration-files) | Centralized device model definitions. |
| [Requirements](Requirements) | Hardware and software prerequisites. |
| [Menu options](Menu-options) | Device-related operational functionality. |
| [Development guidelines](Development-guidelines) | Implementation and maintenance practices. |
| [Testing and validation](Testing-and-validation) | Device compatibility and regression testing. |
| [Release management](Release-management) | Introduction and removal of device support. |
| [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) | Device compatibility troubleshooting. |
| [Backup and recovery](Backup-and-recovery) | Firmware and operational recovery considerations. |

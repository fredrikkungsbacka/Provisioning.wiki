# Supported devices

## Overview

The Cisco Provisioning Script supports standardized provisioning, configuration, firmware management and operational maintenance of Cisco network devices.

Device support is based on centralized model definitions, reusable application functionality and model-specific configuration behavior.

Hardware-specific characteristics should be maintained separately from application logic wherever practical.

## Supported device inventory

The authoritative source of configured device models is `models.json`.

This file contains model identifiers and associated technical characteristics used by the application.

A separate manually maintained device inventory is intentionally avoided in this documentation to prevent duplication and inconsistencies.

Refer to the current operational version of `models.json` for configured device models.

> [!IMPORTANT]
> The presence of a device model in `models.json` does not independently establish that every application operation has been validated for that model.

Device compatibility also depends on the network operating system, firmware, hardware configuration and intended operation.

## Device model definitions

Model definitions provide the technical information required by model-dependent operational functions.

| Configuration area | Purpose |
|---|---|
| Model identifier | Identification of the connected device. |
| Firmware | Target software version, image and installation characteristics. |
| Access interfaces | Identification and configuration of access ports. |
| Trunk interfaces | Identification and configuration of trunk ports. |
| Network modules | Identification of supported modular interfaces. |
| Stacking | Handling of conventional hardware stacking. |
| Horizontal stacking | Identification of applicable horizontal stacking capabilities. |
| Hardware capabilities | Model-specific characteristics affecting operational behavior. |

The configuration structure must remain compatible with the application implementation.

Refer to [Configuration files](Configuration-files).

### Model definition conventions

Model definitions use explicit Boolean values to represent unavailable or disabled capabilities.

Interface definitions may contain an array of interface ranges or the Boolean value `false`.

Each interface range consists of three strings:

- Interface name prefix.
- First interface number.
- Last interface number.

Both interface number boundaries are inclusive.

Optional management interfaces and network module definitions use `false` when they are not applicable.

Configured data types must be preserved. Empty arrays, empty strings, `null` and `false` must not be treated as interchangeable values.

The application derives additional runtime properties during model detection, including the detected model identifier and a comparable major/minor firmware version tuple.

These derived properties should not be maintained manually in the configuration file.

Refer to [Configuration files](Configuration-files) for general configuration file conventions and management procedures.

## Automatic model detection

The `get_model()` function identifies the connected device and retrieves its model-specific configuration.

Model information is retrieved through the device CLI using:

```text
show version | inc Model [Nn]umber
```

The application compares the returned information against the model identifiers defined in `models.json`.

The detection procedure includes:

1. Read the model configuration file.
2. Retrieve model information from the connected device.
3. Compare the returned information against configured model identifiers.
4. Select the matching model definition.
5. Prepare model-specific runtime information.
6. Return the detected model and operation status.

Model detection is retried up to five times to accommodate incomplete terminal output.

### Detection results

| Status | Description |
|---|---|
| `success` | A matching model definition was identified. |
| `nomatch` | No matching model definition was identified. |
| `error` | The model configuration file could not be read or decoded successfully. |

Operational functions use the returned model configuration to determine applicable device behavior.

### Model identifier matching

The current implementation uses substring matching against the device-reported model information.

The first matching model definition is selected.

Model identifiers must therefore be sufficiently specific to distinguish between hardware variants requiring different configuration behavior.

Overlapping identifiers may cause an incorrect model definition to be selected.

Particular attention should be given to devices with similar product identifiers but different interface quantities, uplink capabilities, stacking capabilities or firmware requirements.

### Unknown devices

An unknown device must not automatically be treated as equivalent to another configured model.

Model-dependent operations should terminate when the connected device cannot be identified reliably.

Before introducing a new model definition, the actual hardware and software characteristics must be established.

## Network operating systems

The application contains functionality for Cisco IOS and Cisco IOS XE.

Differences between these operating systems may affect:

- CLI syntax and command output.
- Firmware installation and boot configuration.
- File system behavior.
- Interface configuration.
- Authentication and security functionality.
- Configuration persistence.
- Terminal synchronization.

Operational functions should account for relevant differences rather than assume identical behavior across operating systems.

### Software version detection

The `get_version()` function retrieves and normalizes the running Cisco IOS or IOS XE version.

The application retrieves software version information through the device CLI using:

```text
show version | inc Cisco IOS Software,|Cisco IOS XE Software,
```

The detected version is returned as a normalized string together with the operation status.

During provisioning, the detected version is compared against the target version defined in the model configuration.

### Version comparison

Software versions must not be interpreted as decimal numbers.

For example, `17.15` represents a later major/minor release than `17.9`.

The `get_model()` function converts the configured target version into a numerical major/minor tuple.

Examples:

| Software version | Major/minor representation |
|---|---|
| `17.9.5` | `(17, 9)` |
| `17.12.4` | `(17, 12)` |
| `17.15.3` | `(17, 15)` |

These tuples support comparisons where only the major and minor version components are relevant.

Complete software version comparisons must also consider maintenance releases, rebuilds and other applicable version components.

## Firmware management

Target firmware information is maintained within the model definitions in `models.json`.

The firmware configuration defines the intended operational software version and applicable installation characteristics.

The `device_upgrade()` function provides firmware installation and upgrade functionality.

### Target firmware version

The configured target version represents the standardized operational firmware version for the device model.

During provisioning, the running software version is compared against the configured target version.

A version mismatch does not necessarily mean that the installed version is older than the target version.

The configured target version must therefore not be interpreted exclusively as a minimum supported version.

### Installation considerations

Firmware management must consider:

- Compatibility between the software image and device model.
- Cisco IOS or IOS XE installation requirements.
- Available storage space.
- Existing software images.
- Boot configuration.
- Required reload behavior.
- Stack and module compatibility where applicable.

### Firmware validation

Changes to target firmware definitions should be validated before operational distribution.

Validation should include:

- Software image availability and integrity.
- Correct model association.
- Successful image transfer and installation.
- Correct boot behavior.
- Successful reload.
- Verification of the running software version.
- Continued compatibility with provisioning and configuration operations.

Changing a firmware definition may affect subsequent provisioning and firmware management operations without requiring a new version of `provisioning.py`.

Refer to [Testing and validation](Testing-and-validation) and [Release management](Release-management).

## Interface management

Interface definitions are maintained as part of the model configuration.

These definitions allow the application to generate device-specific configuration without unnecessarily duplicating interface handling logic.

### Access interfaces

Access interface definitions identify interfaces intended for standardized access port configuration.

Applicable operations may include:

- Access VLAN configuration.
- Network access control.
- Authentication configuration.
- Port security.
- Interface reset and preparation.

### Trunk interfaces

Trunk interface definitions identify interfaces intended for standardized trunk configuration.

Applicable operations may include:

- Internal trunk configuration.
- KBN trunk configuration.
- VLAN configuration.
- Uplink preparation.

Access and trunk classifications represent the intended operational use of interfaces and must remain consistent with the physical device configuration.

### Interface naming

Cisco device families may use different interface naming and numbering conventions.

Examples include:

| Interface type | Example |
|---|---|
| Gigabit Ethernet | `GigabitEthernet1/0/1` |
| Ten Gigabit Ethernet | `TenGigabitEthernet1/1/1` |
| Twenty-Five Gigabit Ethernet | `TwentyFiveGigE1/1/1` |
| Forty Gigabit Ethernet | `FortyGigabitEthernet1/1/1` |
| Hundred Gigabit Ethernet | `HundredGigE1/1/1` |

Actual interface names and numbering depend on the device model, installed modules and stack configuration.

Interface definitions must correspond to the actual hardware and supported CLI syntax.

Incorrect definitions may result in incomplete configuration or modification of unintended interfaces.

## Modular hardware

Some device models provide additional interfaces through replaceable network modules.

Module compatibility must be considered separately from the base device model.

During provisioning, applicable device inventory information is used to identify installed network modules.

Configured module identifiers are compared against the reported inventory.

Where a supported module is identified, its associated interface definitions may be included in the provisioning workflow.

New module definitions should consider:

- Module product identifier.
- Interface types and quantities.
- Interface numbering.
- Supported speeds.
- Base device compatibility.
- Network operating system requirements.
- Intended access or trunk functionality.

Support for a base device model does not automatically establish support for every compatible network module.

## Stack management

The application uses model-specific stacking capabilities and device-reported stack information to determine applicable interface ranges.

### Conventional stacking

The `stacking` property in the model definition indicates whether conventional stack detection is applicable.

The `get_stack()` function retrieves stack information using:

```text
show switch stack-ports | include Ok|OK
```

The function uses detected stack member information to expand the configured access and trunk interface ranges.

Where stacking is unsupported, disabled or not detected, the original model-specific interface definitions are used according to the implemented detection logic.

Stack-related validation should include:

- Standalone operation.
- Multiple stack members.
- Non-default member numbering.
- Correct access and trunk interface ranges.
- Missing or unavailable stack members.
- Supported hardware combinations.
- Firmware compatibility.

Mixed-model stacks must not be assumed to be compatible solely because individual member models are supported.

Stack detection identifies applicable stack members but does not independently establish that all members have identical hardware characteristics.

Generated interface ranges must therefore be validated against the actual stack composition, particularly when members differ in interface quantities, uplink capabilities or hardware configuration.

### Horizontal stacking

The `hstack` property identifies models with applicable horizontal stacking capabilities.

The provisioning workflow includes a separate horizontal stack detection routine.

Its intended purpose is to prevent provisioning of devices with active horizontal stack configurations where this would be unsuitable.

Horizontal stack detection and its associated provisioning restrictions must be validated independently of conventional stacking.

## Operation-specific compatibility

Different application operations have different device compatibility requirements.

| Operation | Primary compatibility considerations |
|---|---|
| Factory default | Reset procedure, file system and startup configuration behavior. |
| Device provisioning | Model definitions, firmware, interfaces and required capabilities. |
| Firmware upgrade | Hardware platform, software image and installation procedure. |
| Access port configuration | Interface naming and supported access control functionality. |
| Trunk port configuration | Interface capabilities and VLAN configuration. |
| VLAN management | Supported VLAN configuration behavior. |
| Interface diagnostics | Command availability and output format. |
| Authentication diagnostics | Supported authentication mechanisms and session information. |
| Bulk operations | Compatibility of supplied commands with each target device. |
| Infrastructure registration | Device identification and external system compatibility. |
| Session management | Connectivity and SecureCRT compatibility. |

Operations that do not directly interact with network devices may have no specific device model requirements.

Refer to [Menu options](Menu-options).

## Introducing new device models

Support for a new device model should primarily be introduced through centralized model definitions and existing reusable functionality.

Model-specific application logic should only be introduced where configuration alone cannot accommodate the required behavior.

### Device information collection

Before creating a new model definition, collect representative CLI output from the target device.

The following commands may provide relevant information, depending on the device platform:

| Command | Purpose |
|---|---|
| `show version` | Model identification and running software version. |
| `show inventory` | Hardware and installed module identification. |
| `show interfaces status` | Interface names, quantities and operational characteristics. |
| `show switch` | Stack member information, where applicable. |
| `show switch stack-ports` | Stack port status, where applicable. |
| `show boot` | Boot configuration and software installation behavior. |
| `show file systems` | Available file systems and storage characteristics. |
| `dir flash:` | Existing files and available flash storage. |

Command availability and output may differ between device families and software versions.

Collected information should be used to establish the actual hardware characteristics rather than relying exclusively on product documentation or similarities to existing device models.

### Implementation procedure

1. Identify the exact device model and hardware characteristics.
2. Retrieve representative CLI output from the device.
3. Identify an existing model definition with comparable characteristics.
4. Create or adapt the corresponding definition in `models.json`.
5. Define the intended firmware and installation characteristics.
6. Define access and trunk interface ranges.
7. Define applicable module and stacking capabilities.
8. Identify required changes to existing application functionality.
9. Validate model detection and representative operational workflows.
10. Document significant changes in the changelog.
11. Distribute the compatible application and model configuration.

Existing model definitions may be used as templates but must not be assumed to be correct for a different hardware variant.

### Validation checklist

Before introducing a new model into operational use:

- [ ] Model identifier is correct and unambiguous.
- [ ] Model detection returns the intended definition.
- [ ] Running software version is detected correctly.
- [ ] Target firmware and installation behavior are validated.
- [ ] Access and trunk interface ranges are correct.
- [ ] Applicable module detection is validated.
- [ ] Applicable stacking behavior is validated.
- [ ] Required configuration commands are supported.
- [ ] Representative provisioning and configuration operations are successful.
- [ ] Existing supported models remain unaffected.
- [ ] Known limitations are documented.

Validation should use representative hardware and software configurations.

Refer to [Testing and validation] and [Release management](Release-management).

## Maintaining existing device support

Existing device support should be reviewed when changes affect:

- Target firmware versions.
- Device CLI behavior.
- Interface definitions.
- Supported network modules.
- Stack configurations.
- Authentication and security features.
- Shared application functionality.

Changes to reusable functions may affect multiple device families and require regression testing beyond the model that initiated the change.

Legacy device support should be retained where operationally required and compatible with applicable security requirements.

Removal of device support should be documented in the changelog.

## Troubleshooting device compatibility

| Symptom | Initial investigation |
|---|---|
| Unknown device | Compare reported model information against `models.json`. |
| Incorrect model detected | Investigate overlapping model identifiers and matching order. |
| Software version not detected | Review CLI output and version parsing. |
| Incorrect target firmware | Verify the model-specific firmware definition. |
| Invalid interface range | Verify physical interface numbering and model configuration. |
| Missing uplink interfaces | Verify installed module identification and definitions. |
| Incorrect stack interface ranges | Verify stack detection, member numbering and interface expansion. |
| Unsupported CLI command | Verify operating system, firmware and hardware capabilities. |
| Unexpected provisioning behavior | Verify the selected model definition and applicable operational logic. |

Successful model detection alone does not establish operational compatibility.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

## Implementation reference

| Function or file | Responsibility |
|---|---|
| `models.json` | Centralized device model definitions. |
| `get_model()` | Device model detection and preparation of model-specific runtime information. |
| `get_version()` | Running software version detection and normalization. |
| `get_stack()` | Stack detection and interface range generation. |
| `device_upgrade()` | Firmware upgrade functionality. |
| `mainmenu2()` | Device provisioning workflow. |

The Python source code remains authoritative for implementation behavior and function signatures.

## Related documentation

- [Configuration files](Configuration-files)
- [Architecture](Architecture)
- [Menu options](Menu-options)
- [Testing and validation](Testing-and-validation)
- [Release management](Release-management)
- [Troubleshooting and known limitations](Troubleshooting-and-known-limitations)
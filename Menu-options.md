# Menu options

## Device management

### 1 – Factory default

Automatically establishes a serial console session using a supported USB-to-serial adapter.

Prompts the user to confirm a factory reset of the switch. The operation removes the existing configuration and VLAN database.

The switch is not automatically rebooted.

### 2 – Provisioning of new device

Provisions a new or previously used switch that has been cleared of its existing configuration (see option 1).

Automatically establishes a serial console session using a supported USB-to-serial adapter. All switch models supported by the organization's network environment can be provisioned.

**Prerequisites**

- The management VLAN must be determined before starting the provisioning process.
- The switch must not contain any previous configuration.
- A supported USB-to-serial adapter must be connected.

**Provisioning process**

- Verifies that the intended hostname and IP address are not already in use.
- Allocates and reserves an available IP address in IPAM.
- Verifies available flash storage and frees up space if required.
- Performs a firmware upgrade, if required, through an interactive dialog.
- Applies the standardized device configuration.
- Registers the switch as a network device in Cisco ISE.
- Creates the corresponding DNS record.

The script adjusts the command transmission rate to prevent serial console buffer overruns and subsequent character loss.

**Interface configuration**

The provisioning process assumes that physical access interfaces are intended for access connectivity and that uplink interfaces are intended for trunk connectivity.

For example, on a typical 24-port switch, the RJ45 interfaces are configured as access ports, while the SFP interfaces are configured as trunk ports.

**Post-provisioning**

Upon completion, the switch is upgraded, configured and ready for deployment.

VLAN 53 and the designated management VLAN (40–46) are configured automatically. Additional VLANs must be created, named and, where applicable, added to KBN trunk interfaces (see option 16).

**Logging**

All CLI activity is recorded in the following log file:

`"My Documents"\SecureCRT\Logs\Provisioning_YYMMDD.log`

### 3 – Add device for monitoring

Registers a switch in SolarWinds and Cisco Catalyst Center.

The device must subsequently be placed on the appropriate network map manually.

The operation may take several minutes and requires no further user interaction if completed successfully.

### 4 – Delete device from all systems

Removes a switch from the following infrastructure systems:

- SolarWinds
- Cisco ISE
- Cisco Catalyst Center
- DNS

### 5 – Rename device in all systems

Renames a network device through an SSH connection and updates its corresponding records in Cisco ISE and Cisco Catalyst Center.

SolarWinds automatically discovers the updated hostname during its scheduled rediscovery cycle, which runs every 30 minutes. No manual synchronization is required.

### 6 – Remanage nodes

Checks the reachability of all unmanaged nodes in SolarWinds using ICMP.

Nodes that respond successfully are returned to a managed state.

### 8 – Add KBN device to ISE

Registers a KBN broadband device as a network device in Cisco ISE.

### 9 – Upgrade of device

Performs a manually initiated firmware upgrade of a switch through an SSH connection, including a scheduled reboot.

## Interface and VLAN configuration

### 10 – Make one internal trunk port

Resets the existing interface configuration and applies the standardized configuration for an internal trunk port.

### 11 – Make one access port

Resets the existing interface configuration and applies the standardized configuration for a Cisco ISE-controlled access port.

### 12 – Make one KBN trunk port

Resets the existing interface configuration and applies the standardized configuration for a KBN trunk port.

### 13 – Make one external access port

Resets the existing interface configuration and applies the standardized configuration for an external access port.

### 14 – Make one ISE exception

Configures a VLAN assignment exception on an existing Cisco ISE-controlled access port.

### 15 – Default one port and set as free

Resets an interface to its default configuration and marks it as available for future use.

### 16 – Add VLAN to switch

Creates or updates one or more VLANs on the connected switch using the centralized VLAN configuration file.

Supports both individual VLAN IDs and comma-separated lists of VLAN IDs.

The operation performs the following steps:

- Validates the supplied VLAN IDs against the centralized VLAN configuration file.
- Creates missing VLANs and applies their standardized names where possible.
- Adds the specified VLANs to the allowed VLAN list of the KBN trunk interface, if present.
- Saves the device configuration.

VLAN IDs that are not defined in the centralized VLAN configuration file are ignored.

## Endpoint management

### 20 – Update endpoint

Updates an existing endpoint in Cisco ISE for MAC Authentication Bypass (MAB).

Supports both individual MAC addresses and comma-separated lists of MAC addresses.

### 21 – Create endpoint

Creates a new endpoint in Cisco ISE without requiring the endpoint to have previously connected to the network.

## Operational diagnostics

### 30 – Show client details from MAC

Retrieves and displays endpoint information based on a specified MAC address.

### 31 – Show authentication sessions on all access ports

Retrieves and displays authentication session information for all access ports on the switch.

### 32 – Show last input on all access ports

Retrieves and displays the last recorded input activity for all access ports on the switch.

This information can be used to identify potentially unused interfaces.

## Session management

### 40 – Connect all serial ports with 9600 baud

Establishes serial console sessions for all detected and supported USB-to-serial adapters using a baud rate of 9600.

### 41 – Connect all serial ports with 115200 baud

Establishes serial console sessions for all detected and supported USB-to-serial adapters using a baud rate of 115200.

### 42 – Connect one SSH session

Establishes an SSH session to a specified device.

### 43 – Add active session to Session Manager

Saves the currently active SecureCRT session to the root folder of Session Manager for future use.

## Bulk operations

### 50 – Run quickfix on multiple devices

Executes a predefined sequence of CLI commands across multiple network devices.

The operation requires two input files:

| File | Content |
|---|---|
| Device list | Target IP addresses, one per line. |
| Command list | CLI commands to execute, one per line. |

The command list must contain the complete sequence of commands, exactly as they would be entered manually in the device CLI. This includes entering configuration mode and saving the configuration, where applicable.

**Example command file**

```text
configure terminal
interface GigabitEthernet1/0/1
description Example
end
write memory
```

Command validation is performed during execution. If a command fails validation, further execution is stopped.

**Caution:** This operation can apply configuration changes to multiple devices. Verify both the device list and the command list before proceeding.

## Help and documentation

### 99 – About

Opens the script documentation in the default web browser.

## Developer utilities

### 100 – Query ID group of endpoint

Retrieves the internal Cisco ISE identifiers associated with an existing endpoint based on its MAC address.

The following identifiers are retrieved and displayed:

- Endpoint group ID
- Endpoint profile ID

These identifiers can be used when configuring endpoint group and profile assignments for automated endpoint management.

*Available to developers only.*

### 101 – Export Passbolt shared folders to file

Exports shared credential data from Passbolt to a JSON file.

The operation performs the following steps:

- Prompts the user to confirm the export of plaintext credentials.
- Authenticates the user against Passbolt, including multi-factor authentication (MFA).
- Retrieves the shared credential data.
- Prompts the user to select a destination file.
- Exports the retrieved data in JSON format.

The current date is used as the default filename.

**Security warning:** The exported file contains credentials in plaintext. It must be stored, transferred and disposed of securely to prevent unauthorized access.

*Available to developers only.*

## Certificate management

### 200 – Create CSR and private key

Generates a new Certificate Signing Request (CSR) and its corresponding private key.

The CSR can be submitted to a Certificate Authority (CA) for certificate issuance.

**Security warning:** The generated private key must be protected against unauthorized access.

*Available to developers only.*

### 201 – Create PFX from existing certificate

Creates a PKCS#12 (PFX) file from an existing certificate and its corresponding private key.

The resulting file can be used to import the certificate and private key into applications and systems that support the PKCS#12 format.

**Security warning:** The resulting PFX file contains a private key and must be handled securely.

*Available to developers only.*

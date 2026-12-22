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

VLAN 53 and the designated management VLAN (40–46) are configured automatically. Additional VLANs must be created, named and, where applicable, added to KBN trunk interfaces.

**Logging**

All CLI activity is recorded in the following log file:

`"My Documents"\SecureCRT\Logs\Provisioning_YYMMDD.log`

### 3 – Add device for monitoring

Registers a switch in SolarWinds and Cisco Catalyst Center.

The device must subsequently be placed on the appropriate network map manually.

The operation may take several minutes and requires
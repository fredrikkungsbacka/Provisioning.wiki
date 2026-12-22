# Integrations

The Cisco Provisioning Script integrates with several infrastructure systems and technical components to provide standardized and automated network management functionality.

These integrations reduce manual administration, improve consistency across infrastructure systems and consolidate operational workflows into a single application.

## Integration overview

| System | Primary purpose | Integration method |
|---|---|---|
| VanDyke SecureCRT | Terminal communication and session management | Native scripting API |
| Cisco Identity Services Engine (ISE) | Network device and endpoint management | REST API |
| Cisco Catalyst Center | Network device inventory and management | REST API |
| Microsoft Active Directory | Directory services and authorization | Windows and PowerShell mechanisms |
| Microsoft PowerShell | Remote command execution | PowerShell Remoting Protocol (PSRP) |
| Microsoft DNS | DNS record management | Remote PowerShell |
| DNS resolver | Hostname and IP address resolution | Operating system resolver |
| SolarWinds IPAM | IP address management | SWIS API |
| SolarWinds NPM | Network monitoring and node management | SWIS API |
| SolarWinds NCM | Network configuration management | SWIS API |
| Cisco Firepower Management Center (FMC) | Firewall management integration | REST API |
| Passbolt | Centralized credential management | REST API and OpenPGP |

Integration-specific configuration is maintained separately from the Python source code.

Refer to [Configuration files](Configuration-files) for additional information.

## Execution environment

### VanDyke SecureCRT

SecureCRT provides the application's execution environment and network device communication capabilities through its native scripting API.

The integration supports:

- Serial console and SSH connectivity.
- Terminal command execution and response processing.
- Session and tab management.
- Session logging.
- Interactive and direct script execution.

Refer to [Architecture](Architecture) for SecureCRT-specific architectural decisions and terminal communication mechanisms.

## Infrastructure systems

### Cisco Identity Services Engine (ISE)

Cisco ISE provides centralized network access control and endpoint management.

**Functionality**

- Registration of network devices.
- Modification of network device information.
- Removal of network device records.
- Creation and modification of endpoints.
- Retrieval of endpoint information.
- Retrieval of endpoint group and profile identifiers.
- Management of endpoints associated with MAC Authentication Bypass (MAB).

**Integration method**

Communication is performed through the Cisco ISE REST APIs, including External RESTful Services (ERS) where applicable.

**Requirements**

- Network connectivity to the applicable Cisco ISE services.
- Access to the required API functionality.
- Valid authentication credentials.
- Appropriate permissions for the requested operation.

**Operational considerations**

Changes to Cisco ISE APIs, endpoint groups, profiles or authorization policies may affect application functionality.

Internal group and profile identifiers must correspond to the current Cisco ISE environment.

Relevant configuration is maintained in `groups.json` and `settings.json`.

### Cisco Catalyst Center

Cisco Catalyst Center provides centralized network infrastructure management.

**Functionality**

- Registration of network devices.
- Modification of network device information.
- Removal of network device records.
- Retrieval of information required by supported operational workflows.

**Integration method**

Communication is performed through the Cisco Catalyst Center REST API.

**Requirements**

- Network connectivity to Cisco Catalyst Center.
- Valid authentication credentials.
- Appropriate API permissions.

**Operational considerations**

API changes and changes to device discovery or inventory management behavior may affect application functionality.

Operations involving Cisco Catalyst Center may require additional processing time before changes become visible in the system.

### Microsoft Active Directory

Microsoft Active Directory provides directory services and supports authentication and authorization within the operational environment.

**Functionality**

- Directory-related information retrieval.
- Support for user and group-based authorization.
- Authentication associated with integrated infrastructure services.
- Support for operations requiring standard or privileged domain credentials.

**Integration method**

Directory-related operations are performed through the applicable Windows and PowerShell mechanisms.

**Requirements**

- Access to the applicable Active Directory environment.
- Valid domain credentials.
- Appropriate permissions for the requested operation.

**Operational considerations**

Changes to directory structures, group memberships, authentication mechanisms or security policies may affect application functionality.

Standard and privileged credentials are maintained separately in Passbolt.

### Microsoft PowerShell

Microsoft PowerShell provides remote execution capabilities for operations involving Windows-based infrastructure services.

**Functionality**

- Remote execution of PowerShell commands.
- Retrieval of information from Windows-based infrastructure services.
- Execution of administrative operations required by supported workflows.

**Integration method**

Remote PowerShell communication is performed using the PowerShell Remoting Protocol (PSRP).

The application uses Python packages supporting remote PowerShell execution and associated authentication mechanisms.

**Requirements**

- Network connectivity to the applicable remote system.
- Availability of the required PowerShell remoting services.
- Supported authentication mechanisms.
- Appropriate permissions to execute the requested commands.

**Operational considerations**

Changes to PowerShell remoting configuration, authentication policies or remote execution permissions may affect application functionality.

### Domain Name System (DNS)

DNS provides hostname resolution and supports standardized device provisioning and management.

#### DNS resolution

The application uses DNS for device identification, hostname resolution and reverse address lookups.

DNS resolution is performed through the operating system's resolver using the Python socket library.

#### DNS record management

The application supports management of DNS records as part of operational device management workflows.

**Functionality**

- Creation of DNS records during device provisioning.
- Removal of DNS records when devices are removed from the operational environment.

**Requirements**

- Access to the applicable DNS infrastructure.
- Functional hostname and IP address resolution.
- Appropriate permissions for operations that modify DNS records.

**Operational considerations**

DNS availability and consistent hostname resolution are prerequisites for several device management and monitoring operations.

Successful DNS resolution does not independently verify device identity or management service availability.

DNS records should remain consistent with device configuration and IP address management information.

### SolarWinds

SolarWinds provides centralized infrastructure monitoring, IP address management and network configuration management.

#### IP Address Manager (IPAM)

**Functionality**

- Retrieval of IP address information.
- Identification of available IP addresses.
- Allocation and reservation of IP addresses during device provisioning.

**Operational considerations**

IP address information must accurately reflect the operational network environment.

Incorrect or outdated information may affect automated address allocation and device provisioning.

#### Network Configuration Manager (NCM)

SolarWinds NCM provides network device configuration management capabilities.

Its integration supports network device management workflows within the SolarWinds environment.

#### Network Performance Monitor (NPM)

SolarWinds NPM provides centralized network monitoring and node management.

**Functionality**

- Automated device discovery and registration.
- Interface discovery and import.
- Removal of network devices.
- Retrieval of unmanaged nodes.
- Restoration of reachable unmanaged nodes to a managed state.

Device discovery uses configured device-specific credentials.

Interface discovery and import are controlled by configuration properties defining interface types, operational states and interface description filters.

Device discovery is an asynchronous operation. The application follows the discovery process and verifies the resulting node inventory.

Monitoring management is logically separate from IP address management, even though both integrations use the SolarWinds platform and SWIS API.

**Integration method**

Communication with SolarWinds is performed through its API interfaces.

**Requirements**

- Network connectivity to the SolarWinds environment.
- Valid authentication credentials.
- Appropriate permissions for the applicable SolarWinds functionality.

**Operational considerations**

Changes to SolarWinds APIs, data structures, discovery mechanisms or access permissions may affect application functionality.

Some operational workflows require additional manual actions within SolarWinds, such as placing newly registered devices on the appropriate network map.

### Cisco Firepower Management Center (FMC)

Cisco Firepower Management Center provides centralized management of supported firewall infrastructure.

**Integration method**

Communication is performed through the Cisco FMC REST API.

**Requirements**

- Network connectivity to Cisco FMC.
- Valid authentication credentials.
- Appropriate API permissions.

**Operational considerations**

Changes to Cisco FMC APIs, authentication mechanisms or managed object structures may affect application functionality.

Operations modifying firewall-related configuration must be evaluated with particular consideration for their potential security and availability implications.

## Security and credential management

### Passbolt

Passbolt provides centralized retrieval of personal and shared authentication credentials.

The integration uses the Passbolt API, OpenPGP and GnuPG to support authenticated and cryptographically verified credential retrieval.

Supported functionality includes:

- Personal and shared credential retrieval.
- Multi-factor authentication.
- Runtime credential caching.
- Shared resource export.
- Offline credential access.

Refer to [Credential management](Credential-management) for authentication workflows, resource formats, cryptographic verification and implementation details.

## Integration management

Infrastructure integrations may be affected by changes to external APIs, authentication mechanisms, permissions and software versions independently of application releases.

Integration-specific functionality should be maintained through dedicated and reusable functions.

### API compatibility

Changes to integrated infrastructure systems may affect:

- Authentication mechanisms.
- API endpoints.
- Request parameters and response structures.
- Supported operations.
- Object identifiers.
- Authorization requirements.
- Pagination and rate limiting.

Application compatibility should be evaluated when integrated infrastructure systems or their API configurations are changed.

API documentation should correspond to the deployed infrastructure system.

Refer to [References](References).

### Integration availability

The availability of individual application functions depends on the availability of their supporting infrastructure systems.

An unavailable integration should not unnecessarily prevent unrelated operations from being performed.

Operations involving multiple infrastructure systems may be partially completed if an integration becomes unavailable.

Successful submission of an API request does not necessarily establish that the intended operation has completed.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations) and [Backup and recovery](Backup-and-recovery) for operational troubleshooting and recovery guidance.

### Security and validation

Requirements and guidance for integration development and maintenance are maintained in the following documentation.

| Area | Reference |
|---|---|
| Integration architecture | [Architecture](Architecture) |
| Authentication and credential handling | [Credential management](Credential-management) |
| Authorization and communication security | [Information security](Information-security) |
| Implementation and error handling | [Development guidelines](Development-guidelines) |
| Integration testing | [Testing and validation](Testing-and-validation) |
| Compatibility and release procedures | [Release management](Release-management) |

## Documentation maintenance

Integration documentation must be maintained alongside the application.

Changes affecting the following areas should be reflected in this documentation:

- Integrated infrastructure systems.
- Integration methods.
- Supported functionality.
- Authentication and authorization mechanisms.
- API compatibility.
- Operational dependencies.
- Known limitations.
- Information security requirements.

Documentation should reflect the actual behavior of the application and the infrastructure systems deployed in the operational environment.

#### Asynchronous operations

Catalyst Center operations may be executed asynchronously.

Successful submission of an API request does not necessarily indicate that the requested operation has completed.

Registration and synchronization operations return a task identifier that can be used to retrieve the operation status.

Where operationally necessary, task completion and the resulting device inventory state should be verified independently.

### SolarWinds Network Performance Monitor

The application integrates with SolarWinds through the SolarWinds Information Service (SWIS) API to manage network monitoring.

The integration supports automated device discovery and registration using configured device-specific credentials.

Interface discovery and import are controlled by configuration properties defining interface types, operational states and interface description filters.

Device discovery is an asynchronous operation. The application follows the discovery process and verifies the resulting node inventory.

Monitoring management is logically separate from IP address management, even though both integrations use the SolarWinds platform and SWIS API.

### DNS

The application uses DNS for device identification, hostname resolution and reverse address lookups.

DNS resolution is performed through the operating system's resolver using the Python socket library.

DNS availability and consistent hostname resolution are prerequisites for several device management and monitoring operations.

Successful DNS resolution does not independently verify device identity or management service availability.

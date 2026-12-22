# Integrations

The Cisco Provisioning Script integrates with several infrastructure systems and technical components to provide standardized and automated network management functionality.

These integrations reduce manual administration, improve consistency across infrastructure systems and consolidate operational workflows into a single application.

## Integration overview

| System | Primary purpose | Integration method |
|---|---|---|
| VanDyke SecureCRT | Terminal communication and session management | Native scripting API |
| Cisco Identity Services Engine (ISE) | Network device and endpoint management | REST API |
| Cisco Catalyst Center | Network device management | REST API |
| Microsoft Active Directory | Directory services and authorization | PowerShell and directory-related operations |
| Microsoft PowerShell | Remote command execution | PowerShell Remoting Protocol (PSRP) |
| SolarWinds IPAM | IP address management | SolarWinds API |
| SolarWinds NCM | Network configuration management | SolarWinds API |
| Cisco Firepower Management Center (FMC) | Firewall management | REST API |
| Passbolt | Centralized credential management | REST API |

Integration-specific configuration is maintained separately from the Python source code.

Refer to [Configuration files](Configuration-files) for additional information.

## Execution environment

### VanDyke SecureCRT

SecureCRT provides the primary execution environment for the application and its communication with network devices.

**Functionality**

- Python script execution.
- Serial console communication.
- SSH connectivity.
- Terminal input and output processing.
- Session and tab management.
- Automated CLI command execution.
- Session logging.
- Integration with Session Manager and the Button Bar.

**Integration method**

The application uses the native SecureCRT scripting API and its runtime objects.

SecureCRT-specific communication mechanisms are used to synchronize command execution, process device responses and accommodate differences between supported network devices.

**Operational considerations**

Reliable terminal communication depends on appropriate synchronization, command timing and terminal buffer handling.

Changes to SecureCRT, its scripting API or its configuration may affect application functionality.

The SecureCRT scripting API is also a determining factor in the application's architectural design.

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

#### Network monitoring and node management

**Functionality**

- Registration of network devices for monitoring.
- Removal of network devices.
- Retrieval of unmanaged nodes.
- Restoration of reachable unmanaged nodes to a managed state.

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

Passbolt provides centralized management of credentials and cryptographic material used by the application.

**Functionality**

- User authentication.
- Retrieval of personal credential resources.
- Retrieval of shared credential resources.
- Support for standard and privileged accounts.
- Multi-factor authentication where required.
- Support for offline credential access through application-managed offline data.

**Integration method**

Communication is performed through the Passbolt REST API.

Cryptographic operations are performed using GnuPG and associated Python packages.

The application uses the user's exported private key as part of the authentication process.

**Requirements**

- A valid Passbolt account.
- A valid exported private key.
- Appropriate permissions to access required credential resources.
- Access to the applicable Passbolt API functionality.
- Ability to complete multi-factor authentication where required.

**Operational considerations**

Passbolt is a central dependency for operations requiring credentials managed by the application.

Offline credential access provides an alternative when connectivity to Passbolt is unavailable, subject to the availability and validity of the required offline data.

Changes to Passbolt authentication mechanisms, API behavior, resource structures or cryptographic requirements may affect application functionality.

Credentials and cryptographic material must be protected throughout their lifecycle.

Refer to [Installation](Installation) and [Requirements](Requirements) for configuration instructions and prerequisites.

## Integration management

### Authentication and authorization

Each integration must use authentication mechanisms appropriate to the target system.

The following principles apply:

- Credentials must be retrieved through approved credential management mechanisms.
- Standard and privileged accounts must be maintained separately where applicable.
- Permissions must be limited to those required by the intended operation.
- Authorization must be enforced by the target system.
- Credentials and authentication tokens must not be unnecessarily retained or exposed.

Application-level authorization does not replace authorization controls implemented by individual infrastructure systems.

### Communication security

Communication with integrated infrastructure systems must be protected using appropriate security mechanisms.

The following principles apply:

- Use encrypted communication where supported.
- Validate server certificates where applicable.
- Protect authentication information during transmission.
- Avoid exposing sensitive information through diagnostic output or logs.
- Apply appropriate connection and response timeouts.

Any intentional deviations from these principles must be justified and documented.

### API compatibility

Infrastructure systems may introduce changes to their APIs independently of the application.

Such changes may affect:

- Authentication mechanisms.
- API endpoints.
- Request parameters.
- Response structures.
- Supported operations.
- Object identifiers.
- Authorization requirements.
- Pagination and rate limiting.

Application functionality must be evaluated when integrated infrastructure systems are upgraded or when their API configurations are changed.

API documentation should correspond to the deployed infrastructure system.

Refer to [References](References) for relevant technical documentation.

### Error handling

Integration-related errors must be handled in a manner that preserves operational integrity and provides meaningful feedback to the user.

The following principles apply:

- Validate API responses before processing returned data.
- Distinguish between authentication, authorization, connectivity and application errors.
- Apply appropriate timeouts.
- Retry operations only when safe and appropriate.
- Verify the outcome of operations that modify external systems.
- Report partially completed operations.
- Identify any remaining manual actions.

An unsuccessful response does not necessarily mean that the requested operation was not performed.

The actual state of the target system should be verified before repeating operations that modify external systems.

### Integration availability

The availability of individual application functions depends on the availability of their supporting infrastructure systems.

An unavailable integration should not unnecessarily prevent unrelated operations from being performed.

Where an operation depends on multiple infrastructure systems, the application must consider the consequences of partial availability and incomplete execution.

Offline functionality should be maintained where technically appropriate and consistent with applicable security requirements.

### Integration testing

Changes affecting an integration should be validated through representative functional testing.

Testing should cover applicable scenarios, including:

- Successful authentication.
- Successful information retrieval.
- Successful creation, modification and removal of objects.
- Insufficient permissions.
- Invalid or unexpected responses.
- Unavailable infrastructure systems.
- Connection and response timeouts.
- Partial execution of operations involving multiple systems.

Successful API communication alone does not establish that an operational workflow functions correctly.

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

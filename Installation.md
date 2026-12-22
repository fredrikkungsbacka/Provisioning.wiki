# Installation

This guide describes how to prepare a Windows workstation for running the Cisco Provisioning Script within SecureCRT.

Before proceeding, ensure that the workstation meets the requirements described in [Requirements](Requirements).

## 1. Synchronize shared files

Synchronize the Network Team's shared document library from Microsoft Teams using Microsoft OneDrive.

Ensure that the shared document library is accessible from Windows File Explorer before proceeding with the installation.

Installation packages are located in the shared directory:

`Programvara\SecureCRT`

## 2. Install SecureCRT

### Software installation

1. Locate the SecureCRT installation package in `Programvara\SecureCRT`.
2. Run the 64-bit installer with administrative privileges.
3. Select **All Profiles** when prompted for the installation scope.
4. Configure SecureCRT to use the following configuration directory:

   `Documents\SecureCRT\config`

### Personal data folder

Enable the personal data folder to separate user-specific data from shared SecureCRT configuration.

Navigate to:

**Options → Global Options → General → Configuration Paths**

Enable the personal data folder.

### Configuration protection

Enable the SecureCRT configuration passphrase through the **Tools** menu.

The passphrase must be handled in accordance with the municipality's information security requirements.

### SSH host key handling

Close SecureCRT before modifying the following configuration file:

`Documents\SecureCRT\config\SSH2.ini`

Add or update the following setting:

```ini
D:"Automatically Accept Host Keys"=00000001
```

> [!NOTE]
> Automatic acceptance of SSH host keys is an intentional configuration decision within the Network Team's operational environment. This facilitates automated connections to network devices, including newly provisioned equipment.

> [!WARNING]
> Automatically accepting SSH host keys reduces the ability to verify the identity of previously unknown SSH servers. The security implications of this configuration must be understood.

## 3. Install Python

Python is required to execute the provisioning script through SecureCRT.

Run the installation script located in:

`Programvara\SecureCRT\python.cmd`

The installation script installs the designated 64-bit Python distribution for the current Windows user.

### Verify the installation

Open a new Windows Command Prompt and execute:

```cmd
python --version
python -m pip --version
where python
```

Verify that:

- Python is available from the command line.
- Python is installed for the current user.
- The Python package manager, pip, is available.

Third-party Python packages required by the provisioning script are automatically verified, installed and maintained by the script.

Manual installation of individual Python packages is normally not required.

## 4. Install GnuPG

GnuPG is required for cryptographic operations associated with the Passbolt integration.

Locate the designated GnuPG installation package in:

`Programvara\SecureCRT`

Run the installer and complete the installation.

### Verify the installation

Open a new Windows Command Prompt and execute:

```cmd
gpg --version
```

Verify that GnuPG is installed and accessible from the command line.

## 5. Configure Passbolt

Passbolt provides centralized credential management for the provisioning script.

A valid Passbolt account and appropriate access permissions are required.

### Export the private key

1. Sign in to Passbolt.
2. Open the user menu in the upper-right corner.
3. Select **Profil** (Profile).
4. Select **Nyckelinspektör** (Key inspector).
5. Select **Privat** (Private).
6. Export the private key to:

   `Documents\SecureCRT\Provisioning`

> [!IMPORTANT]
> The exported private key is required for the provisioning script to authenticate against Passbolt.

> [!WARNING]
> The exported private key is sensitive cryptographic material. It must be protected against unauthorized access and must not be distributed, uploaded to source code repositories or stored in unauthorized shared locations.

### Configure personal credentials

Navigate to:

**Min arbetsyta → Privat** (My workspace → Private)

Create the following personal credential resources:

| Resource name | Purpose |
|---|---|
| `AD Admin` | Privileged Active Directory credentials. |
| `AD User` | Standard Active Directory credentials. |
| `ISE User` | Standard Cisco ISE credentials. |
| `ISE Admin` | Privileged Cisco ISE credentials. |

Each resource must contain the corresponding username and password.

> [!IMPORTANT]
> Resource names must match the names specified above exactly, as they are used by the provisioning script to identify and retrieve the appropriate credentials.

### Credential maintenance

When the password associated with an Active Directory or Cisco ISE account is changed, update the corresponding credential resource in Passbolt.

If the Passbolt private key or its protection is changed, export the updated private key and replace the existing local copy.

## 6. Install USB-to-serial drivers

USB-to-serial drivers are required when performing operations through a physical serial console connection.

Windows may automatically install the required drivers. If an adapter is not detected correctly, install the corresponding driver from the shared software directory.

The following manufacturers are supported:

| Manufacturer | Driver location |
|---|---|
| Cisco | `Programvara\SecureCRT\Cisco` |
| ATEN | `Programvara\SecureCRT\Aten` |
| Prolific | `Programvara\SecureCRT\Prolific` |
| FTDI | `Programvara\SecureCRT\FTDI` |
| Silicon Labs | `Programvara\SecureCRT\SILabs` |

### Silicon Labs

Navigate to:

`Programvara\SecureCRT\SILabs\CP210x_Universal_Windows_Driver`

Right-click the following file and select **Install**:

`silabser.inf`

### Verify serial connectivity

Connect the USB-to-serial adapter and open Windows Device Manager.

Verify that:

- The adapter is detected correctly.
- A COM port has been assigned.
- No driver-related warnings or errors are displayed.

Only adapters supported by the provisioning script should be used for automated serial console operations.

## 7. Optional configuration

### Cisco CLI syntax highlighting

A separate syntax highlighting configuration is available for Cisco CLI sessions in SecureCRT.

The configuration is maintained in the following GitHub repository:

[SecureCRT Cisco Keywords](https://github.com/fredrikkungsbacka/keywords)

Download the `Cisco.ini` file and save it to:

`Documents\SecureCRT\config\Keywords`

Configure SecureCRT to use the **Cisco** keyword highlighting profile in the default session settings or in individual sessions.

This configuration improves terminal readability but is not required for the provisioning script to operate.

### SecureCRT Button Bar

Frequently used operations may be added to the SecureCRT Button Bar for direct execution.

Configure a button to execute the provisioning script and provide the corresponding menu option number as an argument.

Refer to [Menu options](Menu-options) for available operations.

## 8. First execution

Start SecureCRT and launch the provisioning script from the **Script** menu.

During initialization, the script verifies its operating environment and required dependencies.

Missing Python packages may be installed automatically. The first execution may therefore take longer than subsequent executions.

Ensure that any reported configuration, dependency or authentication issues are resolved before performing operational tasks.

## 9. Installation verification

Before considering the installation complete, verify the following:

### Operating environment

- [ ] The Network Team's shared document library is accessible.
- [ ] SecureCRT is installed and configured correctly.
- [ ] The SecureCRT personal data folder is enabled.
- [ ] The SecureCRT configuration passphrase is enabled.
- [ ] SSH host key handling is configured as specified.
- [ ] Python is installed and accessible to the current user.
- [ ] pip is available and functional.
- [ ] GnuPG is installed and accessible.

### Credential management

- [ ] The Passbolt private key has been exported to the designated directory.
- [ ] The `AD Admin` resource exists in Passbolt.
- [ ] The `AD User` resource exists in Passbolt.
- [ ] The `ISE User` resource exists in Passbolt.
- [ ] The `ISE Admin` resource exists in Passbolt.
- [ ] All credential resources contain valid credentials.

### Operational verification

- [ ] Required USB-to-serial adapters are detected correctly, where applicable.
- [ ] The provisioning script starts without initialization errors.
- [ ] Required infrastructure systems are accessible.
- [ ] The main menu displays the operations permitted for the current user.

The installation should be considered complete when all applicable verification steps have been performed successfully.

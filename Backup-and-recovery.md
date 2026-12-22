# Backup and recovery

## Overview

The Cisco Provisioning Script depends on application source code, configuration files, workstation software, authentication information and supporting infrastructure systems.

Recovery requires a compatible combination of these components rather than restoration of the Python source code alone.

This document describes backup requirements, recovery procedures and operational recovery limitations specific to the application.

Applicable organizational backup, retention and information security requirements take precedence over this documentation.

## Recovery scope

Recovery is divided into four distinct areas.

| Recovery area | Purpose |
|---|---|
| Application recovery | Restore a functional application version and compatible configuration. |
| Workstation recovery | Recreate the local execution environment. |
| Credential recovery | Restore authorized access to required authentication information. |
| Operational recovery | Recover from unsuccessful or unintended infrastructure changes. |

Application recovery does not automatically reverse changes previously applied to network devices or supporting infrastructure systems.

## Backup inventory

The following components should be considered when establishing backup and recovery capabilities.

| Component | Primary location | Recovery method |
|---|---|---|
| `provisioning.py` | GitHub repository | Git repository backup. |
| `CHANGELOG.md` | GitHub repository | Git repository backup. |
| Development configuration | GitHub repository | Git repository backup. |
| GitHub Wiki | Separate Wiki repository | Independent Git repository backup. |
| `settings.json` | Shared document library | Protected file backup or version history. |
| `models.json` | Shared document library | Protected file backup or version history. |
| `networks.json` | Shared document library | Protected file backup or version history. |
| `groups.json` | Shared document library | Protected file backup or version history. |
| `vlans.json` | Shared document library | Protected file backup or version history. |
| `personalsettings.json` | User-specific storage | Protected backup or recreation. |
| SecureCRT configuration | Configured SecureCRT directories | Protected configuration backup. |
| Installation resources | Shared document library | Approved software distribution source. |
| Python dependencies | Local Python environment | Reinstallation and dependency information. |
| Passbolt resources | Passbolt | Platform-specific recovery procedures. |
| Passbolt private key | Protected user-specific storage | Authorized key backup or account recovery. |
| Offline credential exports | Protected storage | Authorized credential export. |
| Operational logs | Local log directory | Protected retention where required. |
| Generated private keys and certificate packages | Designated output locations | Applicable certificate and key management procedures. |

Backup frequency and retention should reflect operational requirements, information sensitivity and applicable organizational policies.

## Source code backup

GitHub maintains the application source code and development history.

An independent repository backup should be maintained to reduce dependency on continued access to the remote repository.

### Create a repository backup

Create a mirror of the primary Git repository:

```bash
git clone --mirror https://github.com/fredrikkungsbacka/Provisioning.git
cd Provisioning.git
git bundle create ../Provisioning-backup.bundle --all
git bundle verify ../Provisioning-backup.bundle
```

The resulting bundle contains the Git references and associated history available in the local mirror.

Store the bundle separately from the active repository.

### Update an existing backup

From the directory containing the existing mirror:

```bash
cd Provisioning.git
git remote update
git bundle create ../Provisioning-backup.bundle --all
git bundle verify ../Provisioning-backup.bundle
```

Use unique or dated backup filenames where historical recovery points must be preserved.

Updating a mirror does not replace the need to retain previous independent backups.

### Restore the repository

Restore the bundle into a new local repository:

```bash
git clone Provisioning-backup.bundle Provisioning-restored
cd Provisioning-restored
git fsck --full
git log --oneline --all
git branch --all
git tag --list
```

Verify the expected source code, commit history, branches, tags and changelog before using the restored repository.

If a complete mirror is required for repository reconstruction, use:

```bash
git clone --mirror Provisioning-backup.bundle Provisioning-restored.git
```

Restoration to a remote repository must be performed separately and under controlled conditions.

### Repository backup limitations

A Git repository backup does not automatically preserve:

- GitHub Issues and pull request metadata.
- GitHub release attachments.
- Repository permissions and settings.
- GitHub Actions secrets and variables.
- Uncommitted local changes.
- Externally hosted files.
- Git LFS objects, where applicable.

These components require separate recovery arrangements where operationally relevant.

## Documentation backup

The GitHub Wiki is maintained in a separate Git repository.

Backing up the primary application repository does not include the Wiki.

### Create a Wiki backup

```bash
git clone --mirror https://github.com/fredrikkungsbacka/Provisioning.wiki.git
cd Provisioning.wiki.git
git bundle create ../Provisioning-wiki-backup.bundle --all
git bundle verify ../Provisioning-wiki-backup.bundle
```

### Update an existing Wiki backup

From the directory containing the existing mirror:

```bash
cd Provisioning.wiki.git
git remote update
git bundle create ../Provisioning-wiki-backup.bundle --all
git bundle verify ../Provisioning-wiki-backup.bundle
```

Retain historical backup files where required.

### Restore the Wiki

```bash
git clone Provisioning-wiki-backup.bundle Provisioning-wiki-restored
cd Provisioning-wiki-restored
git fsck --full
git log --oneline --all
```

Verify:

- Markdown documentation pages.
- Page history.
- `_Sidebar.md`.
- `_Footer.md`.
- Images and supporting files stored in the repository.
- Internal documentation links.

Externally hosted images, attachments and linked resources are not included in the Wiki repository backup.

### GitHub Desktop

The Wiki repository can also be cloned through GitHub Desktop using its repository URL:

```text
https://github.com/fredrikkungsbacka/Provisioning.wiki.git
```

Use GitHub Desktop to fetch and pull changes before creating a backup.

A file-based backup of the local repository must include the hidden `.git` directory to preserve locally available Git history.

A standard local clone may not contain all remote references and should not be considered equivalent to a mirror backup.

## Shared configuration recovery

The operational application depends on centrally maintained configuration files.

Application source code and configuration files should be backed up as compatible sets.

### Shared document library

The operational application and its supporting files are distributed through the Network Team's shared document library and synchronized locally through OneDrive.

> [!IMPORTANT]
> File synchronization is not an independent backup mechanism.

Accidental deletion, corruption, unauthorized modification and incompatible configuration changes may also be synchronized.

Document library version history and recovery functionality may provide additional protection, subject to configured retention and recovery capabilities.

### Restore shared application files

1. Identify the intended application version.
2. Identify compatible versions of the shared configuration files.
3. Restore the required application and supporting files.
4. Verify JSON syntax and required configuration properties.
5. Verify environment-specific configuration values.
6. Verify file integrity and access permissions.
7. Confirm synchronization to representative workstations.
8. Validate application startup and affected functionality.

Individual files should not be restored from unrelated recovery points without evaluating compatibility.

Refer to [Configuration files](Configuration-files) and [Release management](Release-management).

## User-specific configuration recovery

User-specific settings are maintained separately from shared application files.

This includes `personalsettings.json`.

User-specific configuration may be restored from a protected backup or recreated through application initialization and installation procedures.

Before restoring user-specific configuration, verify:

- Correct user identity.
- Application version compatibility.
- Local file paths.
- File permissions.
- Availability of required authentication resources.

Configuration belonging to another user must not be restored without appropriate review.

Recreation is preferable where configuration can be safely regenerated and historical settings are not required.

## SecureCRT recovery

SecureCRT provides the application's execution environment.

Recovery should include applicable configuration and personal data directories.

Relevant configuration includes:

- Saved sessions and Session Manager configuration.
- Button Bar definitions.
- Global and default session settings.
- Keyword highlighting definitions.
- Logging preferences.
- SSH host key information.
- Personal data configuration.
- Script execution settings.

### Restore SecureCRT configuration

1. Install SecureCRT according to the current installation procedure.
2. Close SecureCRT before restoring configuration files.
3. Restore configuration and personal data to their intended locations.
4. Provide the configuration passphrase where required.
5. Start SecureCRT.
6. Verify saved sessions, Button Bar definitions and script references.
7. Verify Python scripting support.
8. Verify applicable SSH security and logging settings.

SecureCRT configuration backups may contain sensitive infrastructure information and authentication-related data.

The configuration passphrase must not be stored in an unprotected form alongside the backup.

Following suspected compromise, previously trusted SSH host key information must be evaluated before restoration.

Refer to [Installation](Installation).

## Python environment recovery

The preferred recovery approach is to recreate a compatible Python environment rather than restore the complete Python installation directory.

### Restore Python

1. Install Python using the approved installation procedure.
2. Verify that Python and `pip` are available to the current user.
3. Verify SecureCRT's Python scripting support.
4. Start the application.
5. Allow the application to verify and install required dependencies.
6. Validate representative operational functionality.

Verify the local Python installation from Windows Command Prompt:

```cmd
python --version
python -m pip --version
where python
```

Check installed package dependency consistency:

```cmd
python -m pip check
```

The Python interpreter used from Command Prompt must also be compatible with the interpreter used by SecureCRT.

### Dependency snapshots

A dependency snapshot may assist in reconstructing a previously validated Python environment.

Create a snapshot using:

```cmd
python -m pip freeze > python-dependencies.txt
```

Where appropriate, restore packages from a previously validated snapshot:

```cmd
python -m pip install -r python-dependencies.txt
python -m pip check
```

A snapshot should originate from the intended application environment and be reviewed before restoration.

A dependency snapshot is not a backup of Python or the package installation files.

The application's automatic dependency maintenance may subsequently introduce newer package versions.

Restoring the Python source code does not automatically restore the associated dependency versions.

Refer to [Release management](Release-management).

## Installation resources

Required installation resources should remain available independently of individual workstations.

Relevant resources include:

- SecureCRT installation packages.
- Python installation packages and installation scripts.
- GnuPG installation packages.
- USB serial adapter drivers.
- Required supporting scripts.
- Approved certificate trust files.
- SecureCRT keyword highlighting definitions.

Previously retained installation packages should be evaluated for compatibility and security before reuse.

Refer to [Installation](Installation) for the current installation procedure.

## Credential recovery

Passbolt is the authoritative source of personal and shared credential resources.

Recovery of the Passbolt platform, its database, encryption material and access permissions must follow the platform's established recovery procedures.

Application backups do not replace Passbolt platform backups.

### User credential recovery

When recovering an individual user's credential access:

1. Verify access to the user's Passbolt account.
2. Recover or export the required private key.
3. Verify availability of the corresponding private key passphrase.
4. Restore the private key to the intended protected location.
5. Verify access to required personal and shared credential resources.
6. Verify multi-factor authentication.
7. Validate application authentication and credential retrieval.

Where the private key or account cannot be recovered, the applicable Passbolt account recovery or re-enrollment procedure must be followed.

Private keys, passwords and recovery information must not be included in ordinary source code or configuration backups.

Refer to [Credential management](Credential-management).

## Offline operational continuity

The application supports offline credential retrieval when connectivity to Passbolt cannot be established.

Offline functionality requires a previously generated compatible credential export and the required personal authentication information.

### Preparation

Offline continuity preparation should include:

- Availability of a current authorized export.
- Protected storage of the export.
- Access by authorized personnel.
- Availability of required personal credentials.
- Compatibility with the operational application.
- Periodic validation under controlled conditions.

> [!WARNING]
> Offline credential exports contain decrypted authentication information in plaintext JSON format.

Offline exports must be protected according to [Information security](Information-security).

### Limitations

Offline credential access does not restore:

- Passbolt service availability.
- Network connectivity.
- Infrastructure system availability.
- Target system authorization.
- Revoked or changed credentials.
- Application source code or configuration files.

An offline credential export is not a complete Passbolt backup.

Refer to [Credential management](Credential-management) for the actual offline retrieval procedure.

## Workstation recovery

Workstation recovery may be required following hardware failure, workstation replacement, operating system reinstallation or user profile corruption.

### Recovery procedure

1. Establish an approved and functional Windows environment.
2. Restore access to the Network Team's shared document library.
3. Configure OneDrive synchronization.
4. Install SecureCRT and restore or recreate its configuration.
5. Install Python, GnuPG and required USB serial adapter drivers.
6. Restore or recreate user-specific application configuration.
7. Restore authorized Passbolt access and private key availability.
8. Verify application and shared configuration availability.
9. Start the application and verify dependency management.
10. Validate authentication, authorization and representative operations.

Follow the current [Requirements](Requirements) and [Installation](Installation) documentation.

Successful installation of individual software components does not establish that the complete execution environment is operational.

## Application recovery

Application recovery restores a functional application version following a software, configuration or dependency-related failure.

### Recovery procedure

1. Identify the affected application version and functionality.
2. Review the changelog and relevant source code changes.
3. Identify a suitable previously validated version.
4. Evaluate configuration, dependency and integration compatibility.
5. Evaluate security implications of restoring an earlier version.
6. Restore the compatible application and supporting files.
7. Verify application initialization.
8. Validate affected functionality.
9. Communicate the recovery action where required.

A previous application version may no longer be compatible with current infrastructure APIs, credentials, firmware or security requirements.

Refer to [Release management](Release-management) for release rollback considerations.

## Operational recovery

Operational recovery concerns changes already applied to network devices and supporting infrastructure systems.

The application must not be assumed to provide transactional rollback across independent systems.

Restoring a previous application version does not reverse previously executed operations.

### Partial execution

An unsuccessful operation may leave some changes applied while other activities remain incomplete.

For example, device provisioning may successfully allocate an IP address and configure a network device before registration in a supporting infrastructure system fails.

Repeating the complete provisioning operation without investigating the actual state may introduce duplicate records, conflicting configuration or additional disruption.

### Recovery procedure

1. Stop further execution of the affected operation where appropriate.
2. Identify the target device and affected infrastructure systems.
3. Review available application logs and terminal output.
4. Establish which changes were successfully applied.
5. Identify incomplete or uncertain activities.
6. Verify the actual state of each affected system.
7. Determine whether changes should be completed, corrected or reversed.
8. Perform controlled recovery actions.
9. Verify operational functionality and consistency between systems.
10. Document significant findings where required.

Relevant systems may include:

| System | Recovery considerations |
|---|---|
| Network device | Running configuration, startup configuration, firmware and management connectivity. |
| Cisco ISE | Network device records, endpoint records and authentication behavior. |
| SolarWinds IPAM | IP address reservations and allocation status. |
| SolarWinds monitoring | Device registration and monitoring status. |
| Cisco Catalyst Center | Device inventory and management status. |
| DNS | Record availability and correctness. |
| Passbolt | Credential availability and consistency with target systems. |

The appropriate recovery actions depend on the operation and actual system state.

### Device configuration recovery

Recovery of network device configuration should follow established device-specific recovery procedures.

Before destructive or high-impact operations, appropriate recovery capabilities should be available.

These may include:

- Previously retained device configuration.
- Console connectivity.
- Compatible firmware images.
- Boot recovery procedures.
- Access to required administrative credentials.
- Recovery of associated infrastructure system records.

The application does not replace infrastructure-level configuration backup or disaster recovery mechanisms.

## Recovery scenarios

| Scenario | Primary recovery action |
|---|---|
| Source code corruption | Restore a validated repository revision. |
| GitHub repository unavailable | Recover from an independent repository backup. |
| Wiki unavailable | Recover from the separate Wiki backup. |
| Shared configuration corruption | Restore compatible configuration files. |
| Incorrect application release | Restore a previously validated application and configuration combination. |
| Python dependency regression | Evaluate and recreate a compatible dependency environment. |
| Workstation failure | Follow the workstation recovery procedure. |
| SecureCRT configuration loss | Restore or recreate the SecureCRT configuration. |
| Passbolt connectivity failure | Evaluate authorized offline credential access. |
| Passbolt private key loss | Follow applicable account or private key recovery procedures. |
| Incomplete provisioning | Investigate actual device and infrastructure system state. |
| Suspected application compromise | Follow incident management procedures and restore trusted components. |

## Recovery following a security incident

Recovery following a security incident requires additional verification.

Previously available backups must not automatically be considered trustworthy.

Recovery may require:

- Verification of backup integrity.
- Identification of a trusted recovery point.
- Credential rotation or revocation.
- Replacement of compromised cryptographic material.
- Verification of repository and distribution permissions.
- Validation of software dependencies.
- Investigation of affected infrastructure systems.

Evidence preservation and incident response activities must follow applicable organizational procedures.

Refer to [Information security](Information-security).

## Recovery verification

Recovery should be validated before unrestricted operational use.

The following checklist should be adapted to the affected components.

### Application and configuration

- [ ] Intended application version restored.
- [ ] Compatible configuration files available.
- [ ] File integrity and permissions verified.
- [ ] Required supporting files available.
- [ ] Application initialization successful.

### Execution environment

- [ ] SecureCRT configuration functional.
- [ ] Python scripting support functional.
- [ ] Required Python dependencies available.
- [ ] GnuPG functional.
- [ ] Applicable serial and SSH connectivity verified.

### Authentication and authorization

- [ ] Passbolt authentication successful.
- [ ] Required credential resources available.
- [ ] User authorization verified.
- [ ] Target system authentication functional.
- [ ] Offline functionality verified where applicable.

### Operational functionality

- [ ] Representative read-only operations successful.
- [ ] Required infrastructure integrations functional.
- [ ] Affected configuration operations validated where appropriate.
- [ ] Actual infrastructure state verified.
- [ ] Outstanding recovery issues documented.

## Backup protection and maintenance

Backup files must be protected according to their contents and information sensitivity.

Source code, configuration files, credential material and operational logs may require different protection and retention arrangements.

Backup arrangements should include:

- Independent recovery copies.
- Restricted access.
- Appropriate storage protection.
- Historical recovery points where required.
- Periodic restoration testing.
- Controlled disposal of obsolete backups.

Recovery time and acceptable data loss should be established according to operational requirements.

The existence of a backup file does not establish recoverability. Recovery procedures should be validated periodically and following significant architectural changes.

Refer to [Information security](Information-security) and [Testing and validation](Testing-and-validation).
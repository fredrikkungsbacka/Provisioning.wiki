# Release management

## Overview

Release management defines how changes to the Cisco Provisioning Script are versioned, validated, documented and distributed to users.

The objective is to ensure that application updates are introduced in a controlled and predictable manner while maintaining operational reliability, security, compatibility and continuity.

A release may include changes to:

- Python source code.
- Application configuration.
- Device model definitions.
- Network definitions.
- Infrastructure system integrations.
- Python dependencies.
- Installation procedures.
- Supporting files.
- Application documentation.

Release management should remain proportionate to the scope and potential operational impact of individual changes.

## Version management

Each released version of the application must have a unique version identifier.

Version information is maintained within the Python module docstring and is used to identify the application version during execution.

Version identifiers provide traceability and establish the chronological order of application releases.

### Version numbering

The application follows [Calendar Versioning (CalVer)](https://calver.org/).

The version numbering convention is:

`YYYY.M.N`

| Component | Description |
|---|---|
| `YYYY` | Year of release. |
| `M` | Month of release. |
| `N` | Sequential release number within the month. |

Examples:

| Version | Description |
|---|---|
| `2027.1.1` | First release in January 2027. |
| `2027.1.2` | Second release in January 2027. |
| `2027.2.1` | First release in February 2027. |

The sequential release number is incremented for each subsequent release within the same calendar month and reset when a new release month begins.

The version identifier represents the release date and sequence rather than the technical significance or backward compatibility of the included changes.

The application does not use Semantic Versioning (SemVer).

Compatibility changes, security improvements and other significant operational changes are communicated through the changelog.

### Version consistency

The application version should be consistent across applicable release information, including:

- Python module docstring.
- Changelog entries.
- Git tags.
- GitHub releases.
- Test documentation.
- Distributed release packages.

Released versions must remain identifiable after subsequent changes have been introduced.

A previously released version identifier must not be reused for different source code.

Historical application versions are documented in [CHANGELOG.md](https://github.com/fredrikkungsbacka/Provisioning/blob/main/CHANGELOG.md).

## Version control

Git and GitHub are used to maintain the application's source code history and support controlled development.

Version control provides:

- Traceability of source code changes.
- Identification of changes between versions.
- Preservation of historical implementations.
- Support for code review.
- Recovery of previous application versions.
- Documentation of technical decisions.
- Identification of changes associated with operational issues.

Changes should be committed regularly and associated with descriptive commit messages.

### Commit messages

Commit messages should clearly describe the purpose of the change.

Messages should:

- Be written in English.
- Use concise and descriptive wording.
- Identify the affected functionality where relevant.
- Describe the purpose of the change.
- Avoid vague descriptions.
- Group related changes where practical.

Examples of descriptive commit messages:

```text
Improve Passbolt authentication error handling
Add support for additional switch models
Correct VLAN validation in menu option 16
Improve SecureCRT terminal synchronization
Update Python dependency definitions
Refactor endpoint management functions
Update installation documentation
```

Avoid messages that provide insufficient context, such as:

```text
Update
Fix
Changes
New version
```

A commit should preferably represent a logically related set of changes.

### Development branches

Development branches may be used when changes require extended development, isolated testing or review before being introduced into the operational application.

Examples of changes suitable for separate branches include:

- Major functionality additions.
- Infrastructure integration redesign.
- Authentication changes.
- Significant architectural changes.
- Experimental functionality.
- Changes affecting multiple operational workflows.

A complex branching model is not required for routine maintenance.

The selected branching approach should support controlled development without introducing unnecessary administrative complexity.

### Git tags

Git tags should be used to identify released versions of the application.

Tags should correspond to the application version identifier.

Examples:

```text
2027.1.1
2027.1.2
2027.2.1
```

An annotated tag may be created using:

```bash
git tag -a 2027.1.1 -m "Release 2027.1.1"
git push origin 2027.1.1
```

Release tags should identify the exact source code revision associated with a released version.

Existing release tags should not be moved or reused.

## Change documentation

All notable changes to the application are documented in [CHANGELOG.md](https://github.com/fredrikkungsbacka/Provisioning/blob/main/CHANGELOG.md), maintained within the application's GitHub repository.

The changelog is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), with project-specific adaptations.

The changelog is the authoritative source of historical application changes.

It provides a chronological record of application development, functional changes, compatibility changes, corrected defects, operational considerations and security improvements.

### Change categories

The following categories are used:

| Category | Description |
|---|---|
| Added | New functionality and capabilities. |
| Changed | Changes to existing functionality or behavior. |
| Fixed | Corrections of identified defects. |
| Caveat | Important considerations, limitations, prerequisites or actions required by users. |
| Security | Security-related improvements and corrections. |
| Removed | Functionality, dependencies or compatibility support that has been removed. |

The `Caveat` category is a project-specific extension to the Keep a Changelog convention.

Categories without relevant changes may be omitted.

### Operational considerations

The `Caveat` category is particularly important for changes that require awareness or action from users and maintainers.

Examples include:

- Changes requiring additional configuration.
- Changes to authentication procedures.
- Required actions following an application update.
- Known compatibility limitations.
- Temporary operational restrictions.
- Required manual intervention.
- Changes affecting established operational workflows.
- Known issues originating from external software or infrastructure systems.

The category should be used when information is necessary for successful or secure operational use of a release.

### Changelog maintenance

The following principles apply:

- Document all notable changes associated with a release.
- Maintain entries in reverse chronological order.
- Use the application's established version numbering convention.
- Categorize changes according to their nature.
- Write entries in clear and concise English.
- Describe changes from an operational or technical perspective.
- Identify changes affecting existing operational workflows.
- Identify changes to compatibility and prerequisites.
- Document required user actions under the Caveat category.
- Format function names, filenames and configuration properties using inline code where appropriate.
- Avoid unnecessary duplication of Git commit history.
- Preserve historical release information.

Changes to the application version and its corresponding changelog entry should be committed together as part of release preparation.

Historical changelog entries should generally be preserved rather than rewritten to reflect current implementation or terminology.

### Changelog template

The following template reflects the established changelog structure:

```markdown
## YYYY.M.N

### Added

- New functionality.

### Changed

- Changes to existing functionality.

### Fixed

- Corrected defects.

### Caveat

- Important considerations and required actions.

### Security

- Security-related improvements and corrections.

### Removed

- Removed functionality or compatibility support.
```

Only categories relevant to the individual release need to be included.

### GitHub releases

GitHub Releases may be used to communicate significant application releases.

Where release notes are published separately, they should be based on the corresponding changelog entry rather than maintained as an independent change history.

Additional release-specific information may be included where necessary, such as:

- Upgrade instructions.
- Required configuration changes.
- Migration procedures.
- Operational considerations.
- Recovery instructions.
- Supporting release artifacts.

The changelog remains the authoritative source of historical application changes.

### Documentation responsibilities

Different documentation mechanisms serve different purposes.

| Documentation | Purpose |
|---|---|
| Git commit history | Detailed technical history of source code changes. |
| Changelog | Authoritative chronological history of notable application changes. |
| Git tags | Identification of specific released source code revisions. |
| GitHub Releases | Optional publication and communication of individual releases. |
| GitHub Issues | Tracking of defects, limitations and development requirements. |
| GitHub Wiki | Documentation of current application behavior, architecture and operational procedures. |

The Wiki should describe the current application rather than duplicate historical release information maintained in the changelog.

## Release preparation

Before preparing a new release, the scope of the included changes should be established.

Release preparation should include:

1. Identify the changes included in the release.
2. Identify affected application functions and operational workflows.
3. Identify affected configuration files.
4. Evaluate dependency and compatibility implications.
5. Evaluate information security implications.
6. Assign the release version identifier.
7. Perform applicable static code analysis.
8. Perform representative functional and regression testing.
9. Resolve or document outstanding findings.
10. Update the changelog.
11. Update relevant Wiki documentation.
12. Identify required user actions.
13. Establish appropriate recovery procedures.
14. Commit the validated release changes.
15. Create the corresponding Git tag where applicable.

The final source code revision intended for distribution must correspond to the validated release.

Refer to [Development guidelines](Development-guidelines) and [Testing and validation](Testing-and-validation).

## Release validation

A release must be evaluated against the applicable validation requirements before operational distribution.

Validation should consider:

- Application startup.
- Configuration compatibility.
- Dependency availability.
- Credential management.
- Authorization.
- Modified operational functionality.
- Existing functionality affected by shared changes.
- Infrastructure system integrations.
- Supported network devices.
- Information security.
- Recovery options.

The required validation scope depends on the potential operational impact of the included changes.

Outstanding issues and incomplete testing must be evaluated before release.

Known limitations should be documented in the changelog when they may affect operational use of the released version.

Persistent limitations should also be reflected in [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

Refer to [Testing and validation](Testing-and-validation) for detailed validation guidance.

## Configuration compatibility

The application depends on external configuration files that must remain compatible with the Python source code.

Changes to the following files may require coordinated release management:

| File | Purpose |
|---|---|
| `settings.json` | Application and environment-specific configuration. |
| `models.json` | Supported network device models and characteristics. |
| `networks.json` | Network definitions. |
| `groups.json` | Cisco ISE group definitions. |
| `vlans.json` | Centralized VLAN definitions. |
| `personalsettings.json` | User-specific application configuration. |

### Coordinated changes

When changes to the source code introduce new configuration requirements, the corresponding configuration changes must be prepared and validated together with the application.

This includes changes to:

- Required properties.
- Property names.
- Data types.
- Configuration structures.
- Supported values.
- System identifiers.
- Dependency definitions.
- File locations.

The distribution process must consider the risk of temporarily combining incompatible versions of the application and its configuration files.

Where practical, configuration changes should be introduced in a manner that maintains compatibility during the transition between application versions.

### Backward compatibility

Backward compatibility should be maintained where practical.

When backward compatibility cannot be maintained:

- Identify the affected configuration files.
- Document the required changes.
- Provide migration instructions where necessary.
- Communicate the compatibility requirements.
- Preserve previous configuration versions for recovery.
- Validate the updated configuration before operational use.

Significant compatibility changes should be documented in the changelog.

Required user actions should be documented under the `Caveat` category.

### User-specific configuration

Changes affecting `personalsettings.json` require particular consideration because this file is maintained individually for each user.

Existing user-specific settings should be preserved where practical.

Application updates must not unnecessarily overwrite or remove personal configuration.

Where migration is required, the migration behavior and its consequences should be documented.

Refer to [Configuration files](Configuration-files).

## Dependency management and releases

The application includes functionality for automatic verification, installation and maintenance of third-party Python packages.

Dependency changes may therefore occur independently of application source code releases.

This introduces an additional compatibility consideration.

Identical application versions may operate with different installed dependency versions on individual workstations.

### Dependency changes

Changes to required Python packages should be evaluated with regard to:

- Compatibility with the supported Python environment.
- Compatibility with existing application functionality.
- Changes to package APIs.
- Security implications.
- Licensing requirements.
- Transitive dependencies.
- Availability of required package versions.

New or removed dependencies must be reflected in the centralized dependency configuration.

Significant changes to dependency requirements or dependency management behavior should be documented in the changelog.

### Dependency reproducibility

Where practical, significant releases should retain information about the dependency versions used during validation.

Installed package versions can be retrieved using:

```cmd
python -m pip list
```

A more detailed dependency snapshot can be generated using:

```cmd
python -m pip freeze
```

The Python environment used during validation should also be identifiable.

Such information may support troubleshooting, compatibility analysis and recovery.

A dependency snapshot does not necessarily represent the application's complete dependency configuration and may include unrelated packages installed in the same Python environment.

Retaining a dependency snapshot does not imply that all package versions must be permanently restricted.

### Dependency-related incidents

If an automatically updated dependency introduces an operational issue, the affected package and version should be identified.

Possible corrective actions include:

- Updating the affected application functionality.
- Adjusting the centralized dependency configuration.
- Temporarily restricting the affected package version.
- Restoring a previously validated dependency version.
- Temporarily restricting affected functionality until compatibility has been restored.

Corrective actions should consider both operational reliability and information security.

Restoring a previous application version does not necessarily restore the Python dependency environment associated with that version.

Any dependency recovery procedure must also consider the application's automatic package maintenance behavior.

## Compatibility management

Compatibility with the operational environment must be considered throughout release preparation and validation.

Relevant compatibility areas include:

| Area | Considerations |
|---|---|
| Windows | Operating system behavior and local execution environment. |
| SecureCRT | Scripting functionality, runtime objects and terminal communication. |
| Python | Language features and runtime compatibility. |
| Python dependencies | Package availability, compatibility and security. |
| GnuPG | Cryptographic operations and credential management. |
| Network devices | Supported models and hardware characteristics. |
| Network operating systems | CLI behavior and supported functionality. |
| Infrastructure systems | API availability and compatibility. |
| Authentication | Supported authentication and authorization mechanisms. |
| Configuration files | Compatible structures, properties and data types. |

Introduction or removal of support for specific software versions or device models should be documented in the changelog.

Current operational requirements should be reflected in [Requirements](Requirements) and [Supported devices](Supported-devices).

Historical compatibility information should remain available through the changelog.

## Release distribution

The application and its shared configuration files are distributed through the Network Team's shared document library.

Users access the shared files locally through OneDrive synchronization.

The distribution process should ensure that:

- The intended application version is distributed.
- Required shared configuration files are available.
- Application and configuration versions are compatible.
- Required supporting files are available.
- Users are informed of significant operational changes.
- Required installation or migration instructions are communicated.
- Previous validated versions remain recoverable.

Development versions should not unintentionally replace the operational application.

### Separation of development and operational distribution

The development and operational distribution environments serve different purposes.

| Environment | Purpose |
|---|---|
| Development environment | Implementation, maintenance and testing of application changes. |
| GitHub repository | Source code version control and change history. |
| GitHub Wiki | Application documentation. |
| Shared document library | Distribution of the operational application and environment-specific configuration. |
| Local workstation | Execution of the application and storage of user-specific configuration. |

Only versions intended for operational use should be introduced into the shared operational distribution location.

Environment-specific files must be maintained in accordance with applicable information security requirements.

### Distribution contents

Depending on the scope of the release, distribution may include:

- `provisioning.py`
- Shared JSON configuration files.
- Required supporting scripts.
- Certificate trust files.
- Installation resources.
- Release-specific instructions.

User-specific configuration files, private keys, credentials and offline credential data must not be included in general release distributions.

### Distribution consistency

Application source code and required configuration changes should be distributed in a coordinated manner.

Particular attention should be given to changes that introduce incompatible configuration structures or new file dependencies.

Where simultaneous distribution cannot be guaranteed, appropriate measures should be considered to prevent execution with incompatible combinations of files.

### Distribution verification

Following distribution, verify that:

- The intended application version is accessible through the shared document library.
- Required configuration files are available.
- Required supporting files are available.
- The application initializes successfully from the distributed location.
- Applicable release-specific functionality remains operational.
- No unintended sensitive information has been included.

OneDrive synchronization should not be considered evidence that all users have received the updated files.

## User communication

Users should be informed when a release introduces changes that affect their operational workflows.

Communication should be proportionate to the significance of the release.

Examples of changes that may require communication include:

- New menu options.
- Changes to existing menu options.
- Modified operational procedures.
- Changes to authentication.
- Changes to installation requirements.
- Required configuration updates.
- Known compatibility limitations.
- Security-related changes.
- Temporary restrictions affecting operational functionality.

The changelog should serve as the primary reference for release-related changes.

Information requiring particular attention should be documented under the `Caveat` category.

Additional communication may be required when users need to perform specific actions before or after updating.

Routine maintenance changes that do not affect operational behavior may require less extensive communication.

## Post-release verification

Following operational distribution, the released version should be evaluated for unexpected behavior.

Post-release verification may include:

- Successful application startup.
- Successful credential retrieval.
- Correct menu presentation.
- Representative operational execution.
- Availability of supporting infrastructure integrations.
- User-reported issues.
- Unexpected errors associated with modified functionality.

Identified issues should be evaluated according to their operational impact.

Where necessary, affected functionality should be restricted until corrective actions have been implemented.

Significant defects should be documented and tracked through an appropriate issue management mechanism.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

## Hotfix releases

A hotfix is a release intended to address an issue requiring expedited correction.

Examples include:

- Application startup failures.
- Authentication failures.
- Critical integration failures.
- Incorrect device configuration.
- Security vulnerabilities.
- Significant operational regressions.

Hotfix releases should be limited to the changes required to address the identified issue.

Unrelated enhancements and refactoring should be avoided.

Expedited release preparation does not remove the requirement for appropriate validation.

A hotfix must receive a new version identifier and be documented in the changelog using the established change categories.

A separate version numbering convention is not required for hotfix releases.

## Release recovery

Previous validated application versions should remain available to support recovery when a newly released version introduces operational issues.

Recovery may involve restoring:

- A previous Python source code version.
- Compatible shared configuration files.
- Required supporting files.
- Previously validated Python dependency versions.

### Application rollback

Before restoring a previous application version:

1. Identify the affected release and reported issue.
2. Review the changelog to identify relevant changes.
3. Identify a suitable previously validated version.
4. Evaluate configuration compatibility.
5. Evaluate dependency compatibility.
6. Evaluate changes to supporting infrastructure systems.
7. Evaluate information security implications.
8. Restore the required compatible application files.
9. Verify application initialization.
10. Validate representative operational functionality.
11. Communicate the recovery action to affected users.

> [!IMPORTANT]
> Restoring a previous application version does not reverse configuration changes already applied to network devices or supporting infrastructure systems.

Operational changes resulting from unsuccessful application execution must be investigated and recovered separately.

### Operational recovery

Operational recovery concerns changes already applied to network devices or supporting infrastructure systems.

Depending on the affected operation, recovery may involve:

- Restoring network device configuration.
- Correcting infrastructure system records.
- Restoring DNS records.
- Correcting IP address allocations.
- Restoring endpoint or device information.
- Re-establishing monitoring functionality.
- Completing partially executed operations.

The current state of affected systems must be established before corrective actions are initiated.

Automatic rollback must not be assumed to be available or appropriate.

### Recovery limitations

A previous application version may no longer be operationally compatible if:

- Infrastructure system APIs have changed.
- Authentication mechanisms have changed.
- Configuration structures have changed.
- Python dependencies are incompatible.
- Required software versions are no longer available.
- Security requirements prevent the use of previous implementations.

Application rollback must therefore be evaluated rather than assumed to be universally applicable.

Refer to [Backup and recovery](Backup-and-recovery).

## Release security

Release preparation and distribution must consider applicable information security requirements.

### Source code repositories

The application architecture separates environment-specific configuration from the Python source code.

This separation supports portability and controlled external distribution.

However, source code and associated documentation may still contain sensitive information.

The following information must not be included in public repositories or unauthorized release packages:

- Passwords.
- Authentication tokens.
- Private cryptographic keys.
- Offline credential data.
- Personal configuration files.
- Sensitive infrastructure information.
- Protected operational logs.
- Sensitive API responses.
- Unapproved environment-specific configuration.

Repository visibility and access permissions must be appropriate for the information being maintained.

### External distribution

Application components intended for external distribution must be reviewed before publication.

The review should consider:

- Hardcoded environment-specific values.
- Internal system identifiers.
- Infrastructure configuration details.
- Authentication information.
- Sensitive comments and docstrings.
- Example configuration files.
- Historical source code changes.
- Changelog entries.
- Wiki documentation.
- Supporting release artifacts.

Removing sensitive information from the current source code does not necessarily remove it from Git history.

### Security-related releases

Changes addressing security vulnerabilities should be documented under the `Security` category in the changelog.

Publicly available release documentation must not unnecessarily disclose sensitive infrastructure information or details that could facilitate exploitation.

Previous application versions containing security vulnerabilities or sensitive information must be handled according to applicable information security requirements.

Refer to [Information security](Information-security) and [Copyright and terms of use](Copyright-and-terms-of-use).

## Release checklist

The following checklist should be adapted to the scope and operational impact of the individual release.

### Preparation

- [ ] Release scope established.
- [ ] Affected functionality identified.
- [ ] Configuration changes identified.
- [ ] Dependency implications evaluated.
- [ ] Compatibility implications evaluated.
- [ ] Security implications evaluated.
- [ ] Application version assigned.

### Validation

- [ ] Applicable static code analysis completed.
- [ ] Identified findings resolved or justified.
- [ ] Modified functionality tested.
- [ ] Relevant regression testing completed.
- [ ] Configuration compatibility verified.
- [ ] Dependency compatibility verified.
- [ ] Operational outcomes verified.
- [ ] Outstanding issues evaluated.
- [ ] Recovery procedures available.

### Documentation

- [ ] Application version information updated.
- [ ] Changelog updated.
- [ ] Changes categorized according to established conventions.
- [ ] Required user actions documented.
- [ ] Known limitations documented.
- [ ] Relevant Wiki documentation updated.
- [ ] Release notes prepared, where applicable.

### Publication and distribution

- [ ] Release contents reviewed for sensitive information.
- [ ] Validated source code changes committed.
- [ ] Git release tag created, where applicable.
- [ ] GitHub Release published, where applicable.
- [ ] Previous validated version recoverable.
- [ ] Application and supporting files distributed.
- [ ] Configuration compatibility maintained during distribution.

### Post-release verification

- [ ] Distributed application version verified.
- [ ] Application initialization verified.
- [ ] Representative operational functionality verified.
- [ ] Required user communication completed.
- [ ] Reported release-related issues evaluated.

## Continuous improvement

Release management practices should evolve alongside the application.

Operational incidents, compatibility issues and unsuccessful releases should be evaluated to identify opportunities for improvement.

Where practical, identified issues should result in improvements to:

- Application functionality.
- Development practices.
- Testing procedures.
- Dependency management.
- Configuration compatibility.
- Release preparation.
- Distribution procedures.
- Recovery capabilities.
- Documentation.

Release management should support reliable operational use without introducing unnecessary administrative overhead.

The objective is to maintain a predictable, traceable, secure and recoverable application lifecycle.

# Release management

## Overview

Release management ensures that application changes are identified, validated, documented and distributed in a controlled manner.

A release may include changes to the Python source code, configuration files, supported devices, infrastructure integrations, dependencies, installation procedures or documentation.

The release process should be proportionate to the operational impact and complexity of the included changes.

## Version management

The application uses Calendar Versioning ([CalVer](https://calver.org/)) rather than Semantic Versioning.

The version identifier follows the format:

`YYYY.M.N`

| Component | Description |
|---|---|
| `YYYY` | Calendar year. |
| `M` | Calendar month. |
| `N` | Sequential release number within the month. |

Examples:

- `2027.1.1`
- `2027.1.2`
- `2027.2.1`

Version identifiers must be unique and must not be reused for different application revisions.

The version identifier does not independently communicate the significance of a change or guarantee backward compatibility.

Compatibility changes and required user actions must be documented in the changelog.

### Version consistency

The application version is maintained in the module docstring of `provisioning.py`.

Where applicable, the same version identifier should be used in:

- The changelog.
- Git tags.
- GitHub Releases.
- Test records.
- Release communication.
- Distribution and recovery references.

The distributed source code must correspond to the intended release version.

## Version control

GitHub is used for application source code version control and development history.

Changes should be committed with clear and descriptive English commit messages.

Unrelated changes should be separated into individual commits where practical.

Development branches may be used for significant changes that require isolation from the main development branch.

Credentials, private keys, offline credential exports and protected environment-specific information must not be committed to unauthorized repositories.

### Git tags

Git tags should be used to identify specific released source code revisions.

An annotated release tag can be created using:

```bash
git tag -a 2027.1.1 -m "Release 2027.1.1"
git push origin 2027.1.1
```

The tag should identify the final validated release commit.

Published release tags should not be reassigned to different commits. Corrections should receive a new version identifier.

## Changelog

The [Changelog](https://github.com/fredrikkungsbacka/Provisioning/blob/main/CHANGELOG.md) is the authoritative source of notable historical application changes.

Its structure is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with an additional `Caveat` category for application-specific operational considerations.

### Change categories

The following categories are used in the established order.

| Category | Purpose |
|---|---|
| `Added` | New functionality and capabilities. |
| `Changed` | Changes to existing functionality or behavior. |
| `Fixed` | Corrected defects and unintended behavior. |
| `Caveat` | Important operational considerations, limitations and required user actions. |
| `Security` | Security-related improvements and corrections. |
| `Removed` | Removed functionality, dependencies or compatibility support. |

Categories without relevant changes may be omitted.

### Caveats

The `Caveat` category should be used when users or maintainers need particular information to operate a release successfully or securely.

Examples include:

- Required configuration changes.
- Modified authentication procedures.
- Required manual intervention.
- Compatibility limitations.
- Temporary operational restrictions.
- Changes affecting established workflows.
- Known issues originating from external systems.

A caveat may accompany an entry in another change category when additional operational guidance is required.

### Changelog maintenance

Changelog entries should:

- Be maintained in reverse chronological order.
- Use the established application version identifier.
- Describe notable changes in clear and concise English.
- Explain operational consequences where relevant.
- Identify compatibility changes and required user actions.
- Avoid unnecessary duplication of Git commit history.
- Preserve historical release information.

The application version and corresponding changelog entry should be committed together during release preparation.

Historical entries should not be rewritten merely to reflect current implementation or terminology.

### Changelog template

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

Only relevant categories need to be included.

## Documentation responsibilities

Different development and documentation mechanisms serve different purposes.

| Source | Purpose |
|---|---|
| Git commit history | Detailed technical history of source code changes. |
| `CHANGELOG.md` | Authoritative history of notable application changes. |
| Git tags | Identification of released source code revisions. |
| GitHub Releases | Optional release publication and communication. |
| GitHub Issues | Optional tracking of defects and development requirements. |
| GitHub Wiki | Documentation of current functionality, architecture and operational procedures. |

GitHub Releases may be used for significant releases.

Where separate release notes are published, they should be based on the corresponding changelog entry rather than maintained as an independent change history.

The Wiki should describe current application behavior and must not unnecessarily duplicate historical changelog entries.

Refer to the documentation principles on [Home](Home).

## Release preparation

Release preparation should establish the scope, operational impact and compatibility of the included changes.

Before distribution:

1. Identify the changes included in the release.
2. Identify affected functions, configuration files and integrations.
3. Evaluate compatibility and security implications.
4. Assign the release version identifier.
5. Perform appropriate static analysis and functional testing.
6. Resolve or document outstanding findings.
7. Update the changelog and affected Wiki documentation.
8. Identify required user actions and recovery considerations.
9. Commit the final validated source code.
10. Create the corresponding Git tag where applicable.

The final revision intended for distribution must correspond to the validated release.

Changes introduced after validation must be evaluated and retested where necessary.

Refer to [Development guidelines](Development-guidelines) and [Testing and validation](Testing-and-validation).

## Configuration compatibility

The application depends on external configuration files that may evolve independently of the Python source code.

Changes affecting configuration structures, required properties, data types or file dependencies must be evaluated before distribution.

Relevant configuration files include:

- `settings.json`
- `models.json`
- `networks.json`
- `groups.json`
- `vlans.json`
- `personalsettings.json`

Shared configuration changes should be coordinated with the corresponding application release.

### Backward compatibility

Backward compatibility should be maintained where practical.

When incompatible configuration changes are introduced:

- Document the affected files and properties.
- Provide migration instructions where required.
- Preserve compatible previous versions for recovery.
- Validate the new application and configuration combination.
- Document required user actions under `Caveat` in the changelog.

### User-specific configuration

Changes affecting `personalsettings.json` require particular consideration because the file is maintained individually for each user.

Existing settings should be preserved where practical.

Application updates must not unnecessarily overwrite or remove user-specific configuration.

Where migration is required, its behavior and consequences should be documented.

Refer to [Configuration files](Configuration-files).

## Dependency management

The application automatically verifies, installs and maintains required Python packages.

Managed dependencies are defined in `settings.json`.

Dependency updates may occur independently of application source code releases.

Consequently, identical application versions may operate with different dependency versions on individual workstations.

### Dependency changes

Changes to managed dependencies should consider:

- Python runtime compatibility.
- Existing application functionality.
- Package API changes.
- Security and licensing implications.
- Transitive dependencies.
- Availability of required package versions.

Added and removed dependencies must be reflected in the centralized dependency configuration.

Significant changes to dependency requirements or package management behavior should be documented in the changelog.

### Dependency reproducibility

For significant releases, information about the Python environment used during validation should be retained where practical.

Installed package versions can be inspected using:

```cmd
python -m pip list
```

A dependency snapshot can be generated using:

```cmd
python -m pip freeze > python-dependencies.txt
```

The snapshot should originate from the Python environment used by the application.

A dependency snapshot may include unrelated packages and does not necessarily represent the application's complete dependency requirements.

Retaining a snapshot does not imply that package versions must be permanently restricted.

### Dependency regressions

If an automatically updated dependency introduces an operational issue, identify the affected package and version before selecting a corrective action.

Possible actions include:

- Updating the affected application functionality.
- Adjusting the centralized dependency configuration.
- Temporarily restricting the affected package version.
- Restoring a previously validated dependency environment.
- Temporarily restricting affected functionality.

Any corrective action must consider the application's automatic dependency maintenance behavior.

Restoring a previous application version does not automatically restore its previous dependency environment.

Refer to [Backup and recovery](Backup-and-recovery) for dependency recovery procedures and [Information security](Information-security) for software supply chain risks.

## Compatibility management

Release validation should consider the components affected by the included changes.

| Area | Compatibility considerations |
|---|---|
| Windows | Local execution environment. |
| SecureCRT | Python scripting, runtime objects and terminal communication. |
| Python | Language features and runtime behavior. |
| Python dependencies | Package APIs and dependency compatibility. |
| GnuPG | Cryptographic operations and Passbolt integration. |
| Network devices | Model-specific capabilities and CLI behavior. |
| Infrastructure systems | API compatibility and authentication. |
| Configuration files | Required properties, structures and data types. |

Current compatibility requirements should be maintained in [Requirements](Requirements) and [Supported devices](Supported-devices).

Historical compatibility changes should be maintained in the changelog.

## Release distribution

The operational application and shared configuration files are distributed through the Network Team's shared document library.

Users access the distributed files locally through OneDrive synchronization.

### Distribution environments

| Environment | Purpose |
|---|---|
| Development environment | Implementation and testing of application changes. |
| GitHub repository | Source code version control. |
| GitHub Wiki | Application documentation. |
| Shared document library | Operational application and configuration distribution. |
| Local workstation | Application execution and user-specific configuration. |

Development revisions should not unintentionally replace the operational application.

Only revisions intended for operational use should be introduced into the shared distribution location.

### Distribution contents

Depending on the release, distribution may include:

- `provisioning.py`
- Shared JSON configuration files.
- Required supporting scripts.
- Certificate trust files.
- Installation resources.
- Release-specific instructions.

User-specific configuration, private keys, credentials and offline credential exports must not be included in general release distributions.

### Distribution consistency

Application source code and required configuration changes should be distributed as compatible sets.

OneDrive synchronization does not guarantee simultaneous delivery of all updated files.

Changes introducing incompatible configuration structures or new file dependencies require particular consideration.

Where coordinated distribution cannot be guaranteed, appropriate measures should be considered to prevent execution with incompatible file combinations.

### Distribution verification

Following distribution, verify that:

- The intended application version is available.
- Compatible configuration and supporting files are available.
- The application initializes from the distributed location.
- Representative affected functionality operates as expected.
- No unintended sensitive information has been distributed.

Successful synchronization on one workstation does not establish that all users have received the release.

## User communication

Users should be informed when a release affects established operational workflows.

Communication should identify relevant changes, required actions, known limitations and any temporary operational restrictions.

The changelog is the primary reference for release-related changes.

Additional communication may be required when users need to perform specific actions before or after updating.

Routine maintenance changes without operational consequences may require less extensive communication.

## Post-release verification

Following operational distribution, evaluate the released version for unexpected behavior.

Particular attention should be given to:

- Application initialization.
- Credential retrieval.
- Menu presentation.
- Modified operational functionality.
- Affected infrastructure integrations.
- User-reported issues.

Significant defects should be investigated and documented.

Affected functionality may need to be restricted until corrective actions have been implemented.

Refer to [Troubleshooting and known limitations](Troubleshooting-and-known-limitations).

## Hotfix releases

A hotfix is a release intended to address an issue requiring expedited correction.

Examples include critical startup failures, authentication failures, integration regressions, incorrect device configuration and security vulnerabilities.

Hotfix releases should:

- Be limited to the required corrective changes.
- Avoid unrelated enhancements and refactoring.
- Receive appropriate functional and regression testing.
- Receive a new version identifier.
- Be documented in the changelog.
- Be distributed through the established operational distribution location.

Expedited release preparation does not remove the requirement for appropriate validation.

## Release rollback

A release may need to be withdrawn or replaced if it introduces significant operational or security issues.

Application rollback should restore a previously validated combination of:

- Application source code.
- Compatible configuration files.
- Required supporting files.
- Compatible dependencies where necessary.

Before restoring a previous release, evaluate its compatibility with current infrastructure systems, device firmware, authentication mechanisms and security requirements.

A previous version must not automatically be considered suitable merely because it was previously operational.

> [!IMPORTANT]
> Application rollback does not reverse changes already applied to network devices or supporting infrastructure systems.

Operational recovery must be performed separately according to the actual state of the affected systems.

Refer to [Backup and recovery](Backup-and-recovery) for recovery procedures.

## Release checklist

The following checklist should be adapted to the scope and operational impact of each release.

### Preparation and validation

- [ ] Release scope and affected functionality identified.
- [ ] Version identifier assigned.
- [ ] Configuration and dependency compatibility evaluated.
- [ ] Security implications evaluated.
- [ ] Applicable static analysis completed.
- [ ] Required functional and regression testing completed.
- [ ] Outstanding findings resolved or documented.

### Documentation and version control

- [ ] Changelog updated.
- [ ] Required user actions documented under `Caveat`.
- [ ] Affected Wiki documentation updated.
- [ ] Final validated revision committed.
- [ ] Git tag created where applicable.
- [ ] Previous compatible version remains recoverable.

### Distribution and verification

- [ ] Intended application and configuration combination distributed.
- [ ] Distribution contents reviewed for sensitive information.
- [ ] Significant changes communicated to users.
- [ ] Application startup verified from the distributed location.
- [ ] Representative affected functionality verified.
- [ ] Post-release issues evaluated.

## Continuous improvement

Operational incidents, compatibility issues, unsuccessful releases and user feedback should be used to improve release preparation and validation.

Release procedures should remain proportionate to the application's operational requirements and should not introduce unnecessary administrative complexity.

Significant changes to the release process should be reflected in this documentation.
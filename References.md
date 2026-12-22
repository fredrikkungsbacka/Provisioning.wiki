# References

This section provides references to technical documentation, API specifications, Python packages and development tools relevant to the development and maintenance of the script.

## SecureCRT

### Scripting and automation

- [SecureCRT Scripting Resources](https://www.vandyke.com/support/tips/scripting/index.html)
- [VanDyke Software – Scripting Forum](https://forums.vandyke.com/showthread.php?t=12857)

The SecureCRT scripting API reference is available in the application's built-in help under the **Scripting** section.

The built-in documentation should be considered the primary reference for SecureCRT-specific objects, methods, properties and runtime behavior.

## Infrastructure systems and APIs

### Cisco Identity Services Engine (ISE)

- [The ERS Online SDK is available directly from the Cisco ISE deployment](https://<primary-pan>:9060/ers/sdk)
- [Monitoring REST API – Session Management](https://developer.cisco.com/docs/identity-services-engine/3.0/#!using-api-calls-for-session-management/session-counter-api-calls)

### Cisco Catalyst Center (formerly DNA Center)

- [API and Developer Documentation](https://developer.cisco.com/docs/dna-center)

### Cisco Firepower Management Center (FMC)

- [The REST API Explorer is available directly from the Cisco FMC deployment](https://<FMC></FMC>/api/api-explorer)

### SolarWinds

- [Orion SDK for Python – GitHub](https://github.com/solarwinds/orionsdk-python)

### Passbolt

- [API Documentation](https://help.passbolt.com/api)
- [py-passbolt – PyPI](https://pypi.org/project/py-passbolt/)

## Python standard library

The following modules are included in the Python standard library and do not require separate installation.

| Module | Purpose | Reference |
|---|---|---|
| `ipaddress` | IPv4 and IPv6 address and network manipulation. | [Documentation](https://docs.python.org/3/library/ipaddress.html) |
| `copy` | Shallow and deep copying of Python objects. | [Documentation](https://docs.python.org/3/library/copy.html) |
| `importlib` | Dynamic module importing and import management. | [Documentation](https://docs.python.org/3/library/importlib.html) |

## Third-party Python packages

### Network and system communication

| Package | Purpose | References |
|---|---|---|
| `requests` | HTTP communication and REST API integration. | [Documentation](https://docs.python-requests.org/en/master/) · [PyPI](https://pypi.org/project/requests/) |
| `urllib3` | HTTP connection management and transport functionality. | [Documentation](https://urllib3.readthedocs.io/en/latest/index.html) |
| `pyserial` | Serial port communication and device discovery. | [PyPI](https://pypi.org/project/pyserial/) · [GitHub](https://github.com/pyserial/pyserial) |
| `pypsrp` | Remote PowerShell execution using the PowerShell Remoting Protocol (PSRP). | [PyPI](https://pypi.org/project/pypsrp/) · [GitHub](https://github.com/jborean93/pypsrp) |
| `pyspnego` | Authentication using SPNEGO, Kerberos and NTLM. | [GitHub](https://github.com/jborean93/pyspnego) |

### Security and cryptography

| Package | Purpose | References |
|---|---|---|
| `cryptography` | Cryptographic operations, certificate management and private key handling. | [Documentation](https://cryptography.io/en/latest/) · [PyPI](https://pypi.org/project/cryptography/) · [GitHub](https://github.com/pyca/cryptography) |
| `passlib` | Password hashing and password hash management. | [PyPI](https://pypi.org/project/passlib/) |
| `python-gnupg` | Python integration with GNU Privacy Guard (GnuPG). | [PyPI](https://pypi.org/project/python-gnupg/) |
| `certifi` | Mozilla-based collection of trusted root CA certificates. | [PyPI](https://pypi.org/project/certifi/) · [GitHub](https://github.com/certifi/python-certifi) |
| `pip-system-certs` | Integration with the operating system's certificate trust store. | [PyPI](https://pypi.org/project/pip-system-certs/) |

### Data processing and file management

| Package | Purpose | References |
|---|---|---|
| `pandas` | Structured data processing and analysis. | [Documentation](https://pandas.pydata.org/) |
| `openpyxl` | Reading, writing and manipulating Excel files. | [Documentation](https://openpyxl.readthedocs.io/) · [PyPI](https://pypi.org/project/openpyxl/) |

## Development and code quality

### Static code analysis

| Tool | Purpose | References |
|---|---|---|
| Pylint | Static code analysis, coding conventions and potential programming errors. | [Documentation](https://pylint.pycqa.org/en/latest/) · [PyPI](https://pypi.org/project/pylint/) |
| Mypy | Static type checking and validation of type annotations. | [GitHub](https://github.com/python/mypy) |
| Bandit | Static security analysis of Python source code. | [PyPI](https://pypi.org/project/bandit/) |

### Python coding standards

- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [PEP 257 – Docstring Conventions](https://peps.python.org/pep-0257/)
- [PEP 484 – Type Hints](https://peps.python.org/pep-0484/)

These standards provide guidance for code formatting, documentation and type annotations. Intentional deviations are described in the architectural considerations and development guidelines.

### Regular expressions

- [Python Regular Expression Documentation](https://docs.python.org/3/library/re.html)
- [RegExr – Regular Expression Development and Testing](https://regexr.com/)

## Reference maintenance

References should be maintained alongside the source code and updated when dependencies, API versions or supporting infrastructure systems change.

Official documentation should be preferred over third-party sources whenever available.

API documentation should correspond to the version of the relevant infrastructure system deployed in the operational environment.

The references listed on this page include both current and historical development resources and should not be considered an authoritative inventory of runtime dependencies.

References marked as **Internal** are only accessible from authorized network environments and must not be included in externally distributed documentation.

# Security Policy

The Ferret project takes the security of its language, runtime, tooling, infrastructure, and ecosystem seriously.

We welcome security reports from researchers, contributors, and users, and encourage responsible, coordinated vulnerability disclosure.

## Supported Versions

Unless otherwise specified by an individual repository, security fixes are prioritized for:

- The latest stable release of actively maintained components.
- The latest pre-release of components under active development.

Older releases, experimental branches, and archived projects are generally not maintained. Security fixes may be backported when warranted by the severity and impact of a vulnerability.

Users are encouraged to keep their Ferret components and dependencies up to date.

## Reporting a Vulnerability

Please do not report suspected security vulnerabilities through public GitHub issues, discussions, or pull requests.

Report vulnerabilities privately using one of the following channels:

- GitHub private vulnerability reporting, where available, under the affected repository's Security tab.
- Email: security@ferretlang.org

When reporting a vulnerability, please include, where applicable:

- The affected repository, component, and version.
- A description of the vulnerability and its potential impact.
- Steps to reproduce the issue.
- A minimal proof of concept.
- Relevant runtime configuration and environmental details.
- Any known mitigations or suggested fixes.

Please remove credentials, personal information, and other sensitive data from your report.

## Scope

This policy covers first-party projects maintained by the MontFerret organization, including:

- The Ferret language, compiler, virtual machine, and standard library.
- Runtime embedding and extension APIs.
- Command-line tools and runtime services.
- Debugging interfaces and communication protocols.
- Official modules, plugins, and editor integrations.
- Module distribution and registry infrastructure.
- Official websites and hosted services.
- Build, release, and software supply chain infrastructure.

Security vulnerabilities in independently maintained third-party modules or integrations should generally be reported to their respective maintainers. Issues affecting the security of the Ferret ecosystem itself may also be reported to us.

## Security Boundaries

Ferret is an embeddable language and runtime whose capabilities are configured by its host application.

The intentional use of capabilities explicitly granted by a host application does not, by itself, constitute a security vulnerability.

We are particularly interested in issues involving:

- Bypassing configured filesystem, network, or execution restrictions.
- Unauthorized access to host resources or sensitive information.
- Execution outside documented runtime security boundaries.
- Cross-session or cross-tenant data exposure.
- Authentication or authorization bypasses.
- Bypassing configured resource and execution limits.
- Unsafe processing of untrusted inputs or serialized artifacts.
- Compromise of module integrity or release infrastructure.

The applicability and severity of a report will be evaluated against the documented security guarantees of the affected component.

## Vulnerability Handling

Upon receiving a report, maintainers will make reasonable efforts to:

1. Acknowledge receipt within seven calendar days.
2. Investigate and assess the validity, severity, and impact of the report.
3. Coordinate remediation with affected maintainers.
4. Prepare fixes, mitigations, and security advisories as appropriate.
5. Coordinate public disclosure with the reporter.

Ferret is a community-maintained open-source project. Response and remediation timelines are best-effort and may vary depending on severity, complexity, and maintainer availability.

## Responsible Disclosure

We ask researchers to:

- Allow maintainers a reasonable opportunity to investigate and remediate vulnerabilities before public disclosure.
- Avoid accessing, modifying, or disclosing data belonging to others.
- Avoid disrupting publicly hosted services.
- Conduct testing in controlled environments whenever possible.

We will make reasonable efforts to coordinate disclosure timelines with reporters and provide attribution when requested.

## Bug Bounty

Ferret does not currently operate a paid bug bounty program. We greatly appreciate responsible security research and contributions to the safety of the ecosystem.

# Microsoft Active Directory Enterprise Guide

A practical field guide for designing, securing, automating, monitoring, and recovering Active Directory Domain Services in enterprise environments. It combines architecture guidance, operational runbooks, PowerShell automation, DNS and DHCP administration, hybrid identity, and validation tests.

> [!CAUTION]
> Review [SECURITY.md](SECURITY.md) before using any script. Test every command in an isolated lab, inspect its scope, and use `-WhatIf` or other dry-run controls where available before touching production.

## Start here

| Goal | Recommended entry point |
| --- | --- |
| Run a repeatable security assessment | [Active Directory Security Assessment Toolkit](https://github.com/mohamedmahersaid/Active-Directory-Security-Assessment-Toolkit) |
| Build a safe practice environment | [Lab playbook](docs/runbooks/lab-playbook.md) |
| Understand the architecture | [AD architecture](architecture/ad-architecture.md) and [forest design](trust-and-forest/forest-design.md) |
| Harden the environment | [Security hardening guide](Active%20Directory%20Security%20Guide/Active%20Directory%20Security%20Hardening%20Guide%20.md) |
| Check domain-controller health | [Health-check guide](health-check/ad-health-check.md) and [PowerShell check](health-check/ad-health-check.ps1) |
| Prepare for recovery | [Domain-controller restore](disaster-recovery/restore-domain-controller.md) and [DR validation](docs/runbooks/dr-validation.md) |
| Investigate account lockouts | [Lockout investigation script](scripts/lockout-investigation.ps1) |
| Operate DNS and DHCP | [DNS overview](DNS-Management/DNS_Overview.md) and [DHCP overview](DHCP-Management/DHCP_Overview.md) |
| Integrate hybrid identity | [Azure AD Connect](hybrid-integration/azure-ad-connect.md) and [hybrid identity](hybrid-integration/hybrid-identity.md) |

## What is included

- Architecture, sites, subnets, forests, trusts, OU design, and Group Policy
- Delegation, privileged access, service accounts, secrets, PKI, and security hardening
- Health checks, audit policies, change monitoring, and Microsoft Sentinel detection material
- Backup, restore, metadata cleanup, disaster-recovery validation, and emergency runbooks
- PowerShell automation for users, groups, passwords, reporting, GPOs, replication, and account lifecycle
- Pester unit and integration tests plus PSScriptAnalyzer configuration
- Azure Bicep examples for lab and multi-domain-controller infrastructure

## Repository map

| Area | Content |
| --- | --- |
| `architecture/`, `configuration/`, `trust-and-forest/` | Core design and topology |
| `delegation-and-security/`, `docs/security/`, `docs/hardening/` | Identity security and privileged operations |
| `health-check/`, `auditing-and-monitoring/`, `docs/monitoring/` | Health, audit, and detection guidance |
| `disaster-recovery/`, `docs/runbooks/` | Recovery and incident runbooks |
| `DNS-Management/`, `DHCP-Management/`, `gpo-management/` | Supporting Windows infrastructure services |
| `scripts/`, `automation/`, `advanced-scripts/` | PowerShell tools and examples |
| `tests/`, `docs/tests/`, `ps-rule/` | Validation and static-analysis material |
| `iac/` | Infrastructure-as-code examples |

## Suggested workflow

1. Read the architecture and security guidance relevant to your forest.
2. Reproduce the scenario using the [lab playbook](docs/runbooks/lab-playbook.md).
3. Review scripts line by line and replace environment-specific values.
4. Run static analysis and applicable tests.
5. Execute with least privilege, capture output, and document rollback steps.

## Contributing and support

Corrections, tested examples, and additional operational scenarios are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For security-sensitive reports, follow [SECURITY.md](SECURITY.md).

Licensed under the [MIT License](LICENSE). Maintained by [@mohamedmahersaid](https://github.com/mohamedmahersaid).

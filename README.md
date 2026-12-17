# Awesome Windows Deployment [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, frameworks, and resources for deploying, imaging, and managing Windows software at scale — MDT, SCCM/MECM, Intune, GPO, PowerShell DSC, Chocolatey, and more.

Maintained by **[OfflineInstallerSetup.com](https://offlineinstallersetup.com)** — verified offline installer links for 793+ applications.

## Contents

- [Imaging & OS deployment](#imaging--os-deployment)
- [Application deployment](#application-deployment)
- [Package managers](#package-managers)
- [Repackaging & sequencing](#repackaging--sequencing)
- [Configuration management](#configuration-management)
- [Scripting & automation](#scripting--automation)
- [Software sources](#software-sources)

## Imaging & OS deployment

- **[Microsoft Deployment Toolkit (MDT)](https://learn.microsoft.com/en-us/mem/configmgr/mdt/)** — Free task-sequence-based OS + app imaging.
- **[Windows ADK](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install)** — Assessment and Deployment Kit; DISM, sysprep, WinPE.
- **[Configuration Manager (MECM/SCCM)](https://learn.microsoft.com/en-us/mem/configmgr/)** — Enterprise OS + app + patch management.
- **[autounattend.xml](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/automate-windows-setup)** — Unattended Windows Setup answer files.

## Application deployment

- **[Microsoft Intune](https://learn.microsoft.com/en-us/mem/intune/)** — Cloud MDM/MAM for Windows, macOS, mobile.
- **[PDQ Deploy](https://www.pdq.com/pdq-deploy/)** — Fast agentless software deployment for SMBs.
- **[PSAppDeployToolkit](https://psappdeploytoolkit.com/)** — Standardized PowerShell wrapper for app installs.
- **[Ninite Pro](https://ninite.com/pro/)** — Bulk install/update of common apps.
- **[Group Policy Software Installation](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/use-group-policy-to-install-software)** — MSI deployment via AD.

## Package managers

- **[Chocolatey](https://chocolatey.org/)** — The Windows package manager; great for automation.
- **[Windows Package Manager (winget)](https://learn.microsoft.com/en-us/windows/package-manager/)** — Microsoft's built-in CLI package manager.
- **[Scoop](https://scoop.sh/)** — Command-line installer for developer tools.

## Repackaging & sequencing

- **[Microsoft Win32 Content Prep Tool](https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool)** — Creates `.intunewin` packages for Intune.
- **[Advanced Installer](https://www.advancedinstaller.com/)** — MSI/MSIX authoring and repackaging.
- **[MSIX Packaging Tool](https://learn.microsoft.com/en-us/windows/msix/packaging-tool/tool-overview)** — Convert legacy installers to MSIX.
- **[NorahPacker](https://norahpacker.com/)** — Windows packaging tool for Intune: finds the newest installer (winget, GitHub, vendor URL or local file), builds the `.intunewin`, writes the install/uninstall commands and detection rules, and smoke-tests the package in Windows Sandbox. Free for organizations under 50 computers.

## Configuration management

- **[PowerShell DSC](https://learn.microsoft.com/en-us/powershell/dsc/overview)** — Desired State Configuration.
- **[Ansible](https://docs.ansible.com/ansible/latest/os_guide/windows.html)** — Agentless config management with Windows support.
- **[Chef](https://www.chef.io/)** / **[Puppet](https://www.puppet.com/)** — Cross-platform config management.

## Scripting & automation

- **[PowerShell](https://learn.microsoft.com/en-us/powershell/)** — The backbone of Windows automation.
- **[Silent Install Cheatsheet](https://github.com/offlineinstallersetup/silent-install-cheatsheet)** — Per-app unattended switches.
- **[Enterprise Software Deployment](https://github.com/offlineinstallersetup/enterprise-software-deployment)** — Workflow + detection guides.
- **[intunewin-sandbox-test](https://github.com/brycessanders-a11y/intunewin-sandbox-test)** — Free MIT PowerShell harness that runs install, detection and uninstall in Windows Sandbox and writes a JSON result.

## Software sources

Verified offline installers — the raw material for any deployment pipeline:

- **[Windows installers](https://github.com/offlineinstallersetup/windows-installer-downloads)** (725+ apps)
- **[Full catalog at offlineinstallersetup.com](https://offlineinstallersetup.com/all)** (793+ apps)

## Contributing

PRs welcome. Add real, actively-maintained tools with an official link. [Open an issue](../../issues) to suggest.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/) — public domain.


# ZAMPP 5.0.2 for Windows

[![Release](https://img.shields.io/github/v/release/zampp-project/xampp4?label=Release&color=0078D4&style=flat-square)](https://github.com/zampp-project/xampp4/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square)](https://zampp.org/)
[![PHP](https://img.shields.io/badge/PHP-8.6.1-777BB4?style=flat-square&logo=php&logoColor=white)](https://github.com/zampp-project/php-addons)
[![Updates](https://img.shields.io/badge/Updates-Authenticated-2E7D32?style=flat-square)](https://github.com/zampp-project/component-updates)
[![License](https://img.shields.io/badge/License-GPL--3.0-555555?style=flat-square)](https://github.com/zampp-project/xampp4)
> [!IMPORTANT]
> **Holiday Notice:** The ZAMPP Development Team will be on holiday break from **December 24, 2026**, through **January 4, 2027**. Support responses may be delayed during this period.
>
> We wish everyone a Merry Christmas and a Happy New Year!
> 
ZAMPP is an independent Windows local development distribution combining Apache, MariaDB, PHP and phpMyAdmin with a native 64-bit Control Panel. Manage services, switch between installed PHP versions, configure local sites and check for updates from one interface.

**[Download ZAMPP 5.0.2 for Windows](https://github.com/zampp-project/xampp4/releases/download/5.0.2/zampp-modernized-5.0.2-windows.zip)** · [Release notes](https://github.com/zampp-project/xampp4/releases/tag/5.0.2) · [Checksums](https://github.com/zampp-project/xampp4/releases/download/5.0.2/SHA256SUMS.txt) · [Official website](https://zampp.org/)

![ZAMPP 5.0.2 dashboard with Apache and MariaDB running](docs/images/zampp-control-panel-5.0.2.webp)

## What's new in 5.0.2

- Automatic first-launch initialization from the Control Panel, with protection against unintended reinitialization of existing installations.
- Native Win64 Control Panel 5.0.2 and independent Upgrade Engine 1.0.2.
- Multi-PHP management, database management, virtual hosts, local SSL management, diagnostics and activity logs.
- GitHub release discovery, PHP add-on discovery and component update infrastructure.
- Independent distribution of Control Panel and Upgrade Engine packages through the official component updates repository.

### Independent component packages

ZAMPP 5.0.2 introduces an independent component distribution architecture, allowing the Control Panel and Upgrade Engine to be maintained separately from the complete ZAMPP distribution.

| Component | Version | Availability |
|---|---|---|
| ZAMPP Control Panel | 5.0.2 (Win64) | [View release](https://github.com/zampp-project/component-updates/releases/tag/control-panel) |
| ZAMPP Upgrade Engine | 1.0.2 (Win64) | [View release](https://github.com/zampp-project/component-updates/releases/tag/upgrade-engine) |

The official component updates repository provides dedicated release categories for Apache, MariaDB, OpenSSL, phpMyAdmin, Perl, Tomcat, Sendmail, FileZilla, Webalizer, WebDAV, the ZAMPP Control Panel and the ZAMPP Upgrade Engine.

**[Browse component releases](https://github.com/zampp-project/component-updates/releases)** · [Component catalog](https://zampp.org/component-updates.php) · [PHP Add-ons](https://github.com/zampp-project/php-addons) · [Update Manager documentation](https://zampp.org/update-manager.php)

> [!NOTE]
> Published component packages do not automatically become installable updates. Authenticated targeted updates require compatible signed offers. The availability of a component release category does not indicate that an update package is currently available.

## Install ZAMPP

1. Download the Windows distribution ZIP above, not GitHub's automatic source archive.
2. Verify its SHA-256 checksum. Extract into a new, empty directory, such as `C:\zampp`.
3. Run `zampp_control.exe` as Administrator and approve first-time initialization. Wait until the Control Panel is ready.
4. Start Apache and MariaDB. Open the [local dashboard](http://localhost/) or [phpMyAdmin](http://localhost/phpmyadmin/).

A 64-bit Windows installation and compatible Microsoft Visual C++ x64 runtime are required. Review the Activity Log if a runtime check fails. Windows may display an unknown publisher warning; SHA-256 verification is not Authenticode verification.

### Verify the distribution

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\zampp-modernized-5.0.2-windows.zip" -Algorithm SHA256).Hash
```

Expected SHA-256:

```text
AFBA18F93DEF8832D5AE0C32A0C0DF9A031F56D0B298EE9C040406FE62863A6B
```

If the checksum differs, do not extract or run the package.

## Included components

| Component | Version |
|---|---|
| Control Panel | 5.0.2 (Win64) |
| Upgrade Engine | 1.0.2 (Win64) |
| Apache | 2.4.72 |
| MariaDB | 12.3.2 |
| PHP | 8.6.1 x64 Thread Safe |
| phpMyAdmin | 5.2.3 |
| OpenSSL | 3.5.10 |

Perl, FileZilla Server, MercuryMail and Tomcat are also bundled. Optional legacy services require separate configuration and validation.

## Multiple PHP versions

Keep multiple PHP versions in one installation and switch the active version from the Control Panel. Browse [PHP add-ons](https://github.com/zampp-project/php-addons/releases) for compatible packages.

1. Open Updates and select PHP Add-ons, or download from the PHP add-ons repository. Verify the ZIP checksum.
2. Stop Apache and close the Control Panel.
3. Extract the numbered PHP folder containing `php.exe` and `php.ini` into `php_versions\` under your ZAMPP installation. Keep existing versions intact.
4. Reopen the Control Panel, select the version under Active PHP, then start Apache.
5. Verify the active PHP version using PHPInfo on the local dashboard.

The Control Panel manages the active `php\` junction. Do not replace it manually. Use legacy PHP only for isolated compatibility testing and review extension and runtime requirements before switching.

Learn more on the official [PHP Add-ons page](https://zampp.org/php-addons.php).

## Update Manager

![ZAMPP 5.0.2 Update Manager showing the installed and GitHub versions match](docs/images/zampp-update-manager-5.0.2.webp)

The integrated Update Manager checks GitHub over HTTPS and provides four areas of update management:

| Area | Purpose |
|---|---|
| ZAMPP Updates | Discover complete distribution releases and compare installed versions. |
| PHP Add-ons | Discover additional PHP versions for your installation. |
| Components | Discover registered components and installed versions where supported. |
| Settings | Review update-related Control Panel settings. |

Failed checks disable unverified downloads. Authenticated targeted updates require compatible signed offers; no historical in-place upgrade is offered for 5.0.2.

The independent Upgrade Engine is designed to validate compatible update packages, retain backups, support rollback and recover interrupted update transactions.

Independent component packages are available in the [component updates repository](https://github.com/zampp-project/component-updates). Their publication does not itself activate automatic updates.

**[Update Manager documentation](https://zampp.org/update-manager.php)** · [Component Updates](https://zampp.org/component-updates.php)

## Migrating from earlier releases

> [!IMPORTANT]
> ZAMPP 5.0.2 supersedes 5.0.1. Do not extract over an existing installation. Historical in-place upgrades are not offered for this release.

Back up websites, export databases and save custom configuration, virtual hosts, certificates and extensions. Stop the old services to avoid port conflicts.

Install 5.0.2 separately, verify the local dashboard and phpMyAdmin, then migrate projects and import database exports. Review custom settings individually rather than copying old configuration or MariaDB data directories wholesale.

Retain your backup until your projects are verified.

## MariaDB shutdown and local security

The Control Panel requests a graceful standalone MariaDB shutdown. If it fails, review the Activity Log, MariaDB log and shutdown credentials before retrying.

If you change the root password, configure a dedicated local shutdown account with the `SHUTDOWN` privilege using `mysql\bin\mysql_shutdown.cnf.example` as a template for `mysql_shutdown.cnf`. Restrict access to the credential file and test Stop from the Control Panel. Keep phpMyAdmin control credentials separate.

ZAMPP is intended for local development, not unrestricted public hosting. Keep services private and protect database credentials, private keys and local secrets. Locally generated HTTPS certificates may require separate trust configuration.

## Official ZAMPP repositories

The ZAMPP project maintains three dedicated GitHub repositories.

| Repository | Purpose |
|---|---|
| [ZAMPP Distribution](https://github.com/zampp-project/xampp4) | Complete Windows distributions, release notes and checksums. |
| [PHP Add-ons](https://github.com/zampp-project/php-addons) | Additional PHP versions for multi-PHP installations. |
| [Component Updates](https://github.com/zampp-project/component-updates) | Independent component packages and authenticated update manifests. |

## Project resources

| Resource | Link |
|---|---|
| Official website | [zampp.org](https://zampp.org/) |
| Downloads | [Download ZAMPP](https://zampp.org/downloads.php) |
| Distribution releases | [ZAMPP releases](https://github.com/zampp-project/xampp4/releases) |
| PHP packages | [PHP Add-ons](https://zampp.org/php-addons.php) |
| Component catalog | [Component Updates](https://zampp.org/component-updates.php) |
| Component releases | [GitHub component releases](https://github.com/zampp-project/component-updates/releases) |
| Update Manager | [Update Manager documentation](https://zampp.org/update-manager.php) |
| Community | [GitHub Discussions](https://github.com/zampp-project/xampp4/discussions) |
| Bug reports | [GitHub Issues](https://github.com/zampp-project/xampp4/issues) |
| Project organization | [ZAMPP Project](https://github.com/zampp-project) |

## Project independence and licensing

ZAMPP is an independent project based on an earlier XAMPP distribution. It is not an official XAMPP release and is not affiliated with, endorsed by, sponsored by or maintained by Apache Friends.

See the [Publication Statement](https://zampp.org/publication_statement.php) and [Legal Notice](https://zampp.org/legal.php).

ZAMPP is released under GPL-3.0. Bundled third-party components retain their respective licenses and ownership.

## ZAMPP intellectual property and AI usage (ZAIPP 1.0)

Copyright © 2026-2027 ZAMPP Project.

Published December 28, 2026. This notice covers eligible original ZAMPP software, integration, packaging, documentation and branding in the distribution. The ZAMPP Project reserves applicable rights in its original contributions and identifiable modifications. Public availability does not itself grant unrestricted rights. Use, redistribution and automated processing remain subject to applicable licenses and law, including existing open-source permissions and lawful exceptions. Modified or unofficial packages must not be falsely represented as official ZAMPP releases.

ZAMPP.org is the authoritative public policy source:

- [ZAMPP AI Usage and Intellectual Property Policy (ZAIPP)](https://zampp.org/zaipp.php)
- [ZAMPP Copyright and AI Usage Notice](https://zampp.org/ai-policy.php)
- [Legal & Official Project Notice](https://zampp.org/legal.php)
- [Publication Statement & Official Source Policy](https://zampp.org/publication_statement.php)
- [Machine-readable ZAIPP policy](https://zampp.org/.well-known/zampp-ai-policy.json)

This documentation notice does not alter existing licenses, third-party rights, previously released packages or their integrity information. It does not imply that historical packages contain ZAIPP notices.


<!-- ZAMPP-TRADEMARK-CLAIMS:BEGIN -->
## ZAMPP trademark and project identity

ZAMPP™, ZAMPP.ORG™, ZAMPP-PROJECT™ and ZAMPP PROJECT™ are trademarks claimed by the ZAMPP Project.

These claims are subject to actual use and applicable law and do not imply federal trademark registration. Lawful third-party use, applicable licenses and third-party trademark rights remain unaffected.

- [Legal & Official Project Notice](https://zampp.org/legal.php)
- [ZAIPP 1.0](https://zampp.org/zaipp.php)
- [Machine-readable policy](https://zampp.org/.well-known/zampp-ai-policy.json)
<!-- ZAMPP-TRADEMARK-CLAIMS:END -->

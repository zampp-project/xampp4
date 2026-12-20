# ZAMPP 5.0.0 for Windows

ZAMPP brings Apache, MariaDB, PHP and phpMyAdmin together for local Windows development. The native 64-bit Control Panel lets you start services, switch PHP versions and check GitHub for updates.

**[Download ZAMPP 5.0.0 for Windows](https://github.com/zampp-project/xampp4/releases/download/5.0.0/zampp-modernized-5.0.0-windows.zip)** · [Release notes](https://github.com/zampp-project/xampp4/releases/tag/5.0.0) · [PHP add-ons](#php-add-ons) · [Community support](https://community.zampp.org/)

![ZAMPP Control Panel 5.0.0 dashboard showing service controls, the activity log and PHP 8.6.1 selected](docs/images/zampp-control-panel-5.0.0.webp)

> [!TIP]
> **Looking for PHP add-ons?** Open [ZAMPP 4.0.5 → Assets](https://github.com/zampp-project/xampp4/releases/tag/4.0.5#assets) and expand **Assets** at the bottom of the page. Select a file named `php-…-addon.zip`. You can use these downloads with the 5.0.0 Control Panel without installing ZAMPP 4.0.5.

## Install ZAMPP

1. Download **`zampp-modernized-5.0.0-windows.zip`** from the [5.0.0 release](https://github.com/zampp-project/xampp4/releases/tag/5.0.0). GitHub’s automatic source archives omit files needed to run ZAMPP.
2. Verify the ZIP using the checksum below. Extract it into a new, empty folder such as `C:\zampp`. Keep any previous installation separate.
3. Run `zampp_control.exe` as Administrator. Wait for **Control Panel Ready** while first-run setup configures the local paths, PHP, MariaDB and localhost certificate.
4. Start **Apache** and **MariaDB**. Open the [local dashboard](http://localhost/) or [phpMyAdmin](http://localhost/phpmyadmin/).

You’ll need 64-bit Windows and a compatible Microsoft Visual C++ x64 runtime. If PHP fails its startup check, review the runtime message in the Activity Log before starting Apache.

### Verify the download

In PowerShell, adjust the path if you saved the ZIP elsewhere.

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\zampp-modernized-5.0.0-windows.zip" -Algorithm SHA256).Hash
```

Expected SHA-256 for the Windows ZIP

```text
A1FD3B11A1B38636FB563574E232E8E5E415ADCAB798C1C5D96F03FD92D93356
```

If the values differ, stop and check the file against the official release. The Control Panel executable is unsigned, so Windows may display an unknown publisher warning.

## PHP add-ons

**PHP 8.6.1 is included.** Download another version only if a project needs it. The [ZAMPP PHP add-on catalog](https://zampp.org/php-addons.php) and [GitHub Releases](https://github.com/zampp-project/xampp4/releases) provide additional download options.

### Download from the Control Panel

1. Open **Updates → Check now** and select **PHP Add-ons**.
2. Enable **Show all versions** to see earlier builds. Enable **Include legacy PHP 7.x** for older projects.
3. Select a package and click **Download ZIP**. Choose a new filename and wait for **SHA-256 verified**.

The Update Manager checks packages across releases, including the 4.0.5 assets. It verifies downloads against GitHub’s SHA-256 digest and leaves installation to you. If a version is older than the one installed in that branch, the download button may be disabled.

### Download directly from GitHub

Choose a version below to download its ZIP from the **4.0.5** release. The links include the package revision where applicable. PHP 8.6.0 is an earlier build than the bundled 8.6.1.

| PHP branch | Add-on downloads, newest first |
|---|---|
| 8.6 | [8.6.0](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.6.0-addon.zip) |
| 8.5 | [8.5.13](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.13-addon.zip) · [8.5.12](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.12-1-addon.zip) · [8.5.11](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.11-addon.zip) · [8.5.10](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.10-addon.zip) · [8.5.9](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.9-addon.zip) · [8.5.8](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.8-addon.zip) · [8.5.7](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.7-addon.zip) · [8.5.6](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.6-addon.zip) · [8.5.5](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.5-addon.zip) · [8.5.4](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.5.4-addon.zip) |
| 8.4 | [8.4.28](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.4.28-addon.zip) · [8.4.27](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.4.27-1-addon.zip) · [8.4.26](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.4.26-addon.zip) · [8.4.25](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.4.25-addon.zip) · [8.4.24](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.4.24-addon.zip) · [8.4.22](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.4.22-addon.zip) · [8.4.20](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.4.20-addon.zip) |
| 8.3 | [8.3.37](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.3.37-addon.zip) · [8.3.36](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.3.36-1-addon.zip) · [8.3.35](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.3.35-addon.zip) · [8.3.33](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.3.33-addon.zip) · [8.3.31](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.3.31-addon.zip) |
| 8.2 | [8.2.36](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.2.36-addon.zip) · [8.2.35](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.2.35-1-addon.zip) · [8.2.34](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.2.34-addon.zip) · [8.2.33](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.2.33-addon.zip) · [8.2.31](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.2.31-addon.zip) · [8.2.12](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-8.2.12-addon.zip) |
| 7.4 (legacy) | [7.4.33](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-7.4.33-addon.zip) |
| 7.3 (legacy) | [7.3.33](https://github.com/zampp-project/xampp4/releases/download/4.0.5/php-7.3.33-addon.zip) |

### Install and switch PHP versions

1. Stop Apache and close the Control Panel.
2. Extract the ZIP into a temporary folder. Locate the numbered folder containing `php.exe` and `php.ini`.
3. Copy that folder into **`php_versions\`** under your ZAMPP installation. Keep existing versions intact.
4. Reopen the Control Panel, choose the version under **Active PHP**, then start Apache.
5. Check **PHPInfo** on the local dashboard to confirm which version Apache loaded.

For PHP 8.5.13, the files should be directly inside the version folder.

```text
C:\zampp\php_versions\8.5.13\php.exe
C:\zampp\php_versions\8.5.13\php.ini
```

If the version is missing from the selector, check for an extra folder such as `php-8.5.13-addon\` between `php_versions\` and `8.5.13\`. The Control Panel manages the active `php\` junction automatically. Leave that folder alone.

Use legacy versions only for isolated compatibility testing. Check your application, extensions and runtime requirements before switching.

## What’s included

| Component | Version |
|---|---|
| ZAMPP Control Panel | 5.0.0 · Windows x64 |
| Apache | 2.4.72 |
| PHP | 8.6.1 |
| MariaDB | 12.3.2 |
| phpMyAdmin | 5.2.3 |
| OpenSSL | 3.5.10 |

The distribution also includes Perl, FileZilla Server, MercuryMail and Tomcat.

### Control Panel highlights

- **Dashboard** shows service status, ports, process IDs, virtual hosts, CPU and memory use.
- **Check Apache** validates the configuration. The Activity Log records startup, PHP selection and shutdown messages.
- **Updates** compares your version with GitHub releases and displays release notes. Configure automatic checks and prereleases under **Updates → Settings**. Checks contact GitHub over HTTPS. Preferences are stored locally per Windows user.
- **Security Inventory** lists available module files. File presence alone does not establish that protection is enabled.

## Migrating from an earlier version

Back up your projects, export your databases and save custom virtual hosts, certificates, extensions and configuration files. Stop the old services before starting the new installation to avoid port conflicts.

Install 5.0.0 in a separate folder. Confirm that the dashboard and phpMyAdmin work, then migrate your projects and import your database exports. Review custom settings individually. Avoid overwriting the new MariaDB data directory or copying old configuration files wholesale. Keep your backup until you have tested your projects.

## MariaDB shutdown and credentials

When MariaDB runs in standalone mode, the Control Panel requests a graceful shutdown. If that request fails, MariaDB stays running. Check the Activity Log, MariaDB log and shutdown credentials before retrying.

If you change the MariaDB root password, configure a dedicated local shutdown account with the `SHUTDOWN` privilege. See the [local shutdown guide](http://localhost/dashboard/docs/mysql-shutdown-cnf.html) after starting Apache.

1. Copy `mysql\bin\mysql_shutdown.cnf.example` to `mysql\bin\mysql_shutdown.cnf`.
2. Enter the credentials for the account you created. Keep the optional phpMyAdmin `pma` control account separate.
3. Restrict access to the credential file and test **Stop** from the Control Panel.

> [!WARNING]
> Keep `mysql_shutdown.cnf`, private keys, database files and local secrets out of public archives and source control. Share only the example configuration.

## Local development and HTTPS

ZAMPP is intended for local development and testing. Keep services private unless you have configured authentication, network restrictions and appropriate security controls. The locally generated HTTPS certificate is self-signed, so browsers may display a trust warning for localhost.

## Support and project information

[Official website](https://zampp.org/) · [Community support](https://community.zampp.org/) · [Report an issue](https://github.com/zampp-project/xampp4/issues) · [All releases](https://github.com/zampp-project/xampp4/releases)

ZAMPP is an independent project based on an earlier XAMPP distribution. It is not an official XAMPP release and is not affiliated with, endorsed by, sponsored by or maintained by Apache Friends. See the [Publication Statement](https://zampp.org/publication_statement.php) and [Legal Notice](https://zampp.org/legal.php).

ZAMPP is released under GPL-3.0. Bundled third-party components retain their respective licenses and ownership.

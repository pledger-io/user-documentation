---
title: Windows Application
description: Install the experimental standalone Pledger.io app for Windows 10.
icon: fab windows
thumbnail: img/getting-started/installation/windows.svg
show_thumbnail: false
type: docs
weight: 3
---
Since release 2.0.0 it is possible to install Pledger.io as a standalone application for Windows 10.
Once installed it will automatically start the server and connect you to it.

>[!WARNING]
> The standalone version of Pledger.io is still experimental.
> Make sure you back up the database regularly to prevent data-loss.
>
> Standalone installers are not published for every release and can lag behind the
> latest version. The [Docker installation](/getting-started/installation/docker/) always
> tracks the newest release.

## Installation

### Java requirements

Starting with version 6.2.0, the Windows installer includes a native server.
You can skip the Java installation.

Versions 5.0.0 through 6.1.0 require Java 25. Download the
[Temurin 25 JDK for Windows](https://adoptium.net/temurin/releases/?os=windows&version=25)
and run the installer. Make sure the installer adds Java to your `PATH`.

### Install Pledger.io

To install the native Windows 10 application please follow the steps below:

1. Download the latest available installer from the [release history](#history)
2. Run the installer and follow the instructions
3. Open **Pledger.io** from the Windows Start menu

>[!TIP]
> The standalone application uses H2 and stores its data locally.
> In version 6.2.0, you can find it in `%APPDATA%\Pledger.io\storage`.

## History

| Version | Release date | Release note | Download |
| --- | --- | --- | --- |
| 6.2.0 | 2026-12-31 | Added a native Windows server, import previews and account review for imported transactions. | [Pledger.io Setup 6.2.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%206.2.0.exe) |
| 6.1.0 | 2026-12-18 | Added scheduled financial health scores. | [Pledger.io Setup 6.1.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%206.1.0.exe) |
| 6.0.4 | 2026-12-04 | Included your own accounts in the balance breakdown. | [Pledger.io Setup 6.0.4.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%206.0.4.exe) |
| 6.0.3 | 2026-10-04 | Fixed metadata loading and made refresh token lifetime configurable. | [Pledger.io Setup 6.0.3.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%206.0.3.exe) |
| 6.0.2 | 2026-09-06 | Fixed account creation during reconciliation and budget expense ordering. | [Pledger.io Setup 6.0.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%206.0.2.exe) |
| 6.0.0 | 2026-07-19 | Redesigned navigation and improved insight detection. | [Pledger.io Setup 6.0.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%206.0.0.exe) |
| 5.1.11 | 2026-07-03 | Fixed large CSV imports and profile exports with missing files. | [Pledger.io Setup 5.1.11.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.11.exe) |
| 5.1.10 | 2026-05-20 | Changed date ranges from years to months. | [Pledger.io Setup 5.1.10.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.10.exe) |
| 5.1.9 | 2026-05-11 | Fixed classification errors and page rendering when OpenID is disabled. | [Pledger.io Setup 5.1.9.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.9.exe) |
| 5.1.8 | 2026-05-11 | Improved settings translations and OAuth token refresh. | [Pledger.io Setup 5.1.8.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.8.exe) |
| 5.1.7 | 2026-05-03 | Fixed missing account icons. | [Pledger.io Setup 5.1.7.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.7.exe) |
| 5.1.6 | 2026-04-08 | Updated Electron and other dependencies. | [Pledger.io Setup 5.1.6.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.6.exe) |
| 5.1.5 | 2026-03-25 | Fixed an issue with the icon pack. | [Pledger.io Setup 5.1.5.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.5.exe) |
| 5.1.4 | 2026-03-25 | Fixed how the build sets environment variables. | [Pledger.io Setup 5.1.4.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.4.exe) |
| 5.1.3 | 2026-03-21 | Fixed account icon updates and page numbers. | [Pledger.io Setup 5.1.3.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.3.exe) |
| 5.1.2 | 2026-03-14 | Fixed transaction summary counts and budget splitting. | [Pledger.io Setup 5.1.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.2.exe) |
| 5.1.1 | 2026-03-06 | Fixed the Docker volume mapping for vector storage. | [Pledger.io Setup 5.1.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.1.exe) |
| 5.1.0 | 2026-03-06 | Improved performance and build times. | [Pledger.io Setup 5.1.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.1.0.exe) |
| 5.0.6 | 2025-12-30 | Fixed import steps and the import job details screen. | [Pledger.io Setup 5.0.6.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.0.6.exe) |
| 5.0.5 | 2025-12-29 | Improved the layout on smaller screens. | [Pledger.io Setup 5.0.5.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.0.5.exe) |
| 5.0.4 | 2025-12-27 | Updated dependencies. | [Pledger.io Setup 5.0.4.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.0.4.exe) |
| 5.0.3 | 2025-12-09 | Removed an unexpected sign-in prompt at startup. | [Pledger.io Setup 5.0.3.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.0.3.exe) |
| 5.0.2 | 2025-12-05 | Fixed category searches and saving transaction suggestions. | [Pledger.io Setup 5.0.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.0.2.exe) |
| 5.0.1 | 2025-12-03 | Fixed transaction extraction from text and transaction form suggestions. | [Pledger.io Setup 5.0.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.0.1.exe) |
| 5.0.0 | 2025-12-02 | Prepare the application for multi set-up. | [Pledger.io Setup 5.0.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%205.0.0.exe) |
| 4.4.3 | 2025-09-02 | Updated translations and dependencies. | [Pledger.io Setup 4.4.3.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.4.3.exe) |
| 4.4.2 | 2025-07-15 | Fixed per-user analysis jobs. | [Pledger.io Setup 4.4.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.4.2.exe) |
| 4.4.1 | 2025-07-13 | Updated the API version. | [Pledger.io Setup 4.4.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.4.1.exe) |
| 4.4.0 | 2025-07-12 | Added spending and pattern detection. | [Pledger.io Setup 4.4.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.4.0.exe) |
| 4.3.4 | 2025-05-27 | Fixed theme loading and delivery of the web interface. | [Pledger.io Setup 4.3.4.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.3.4.exe) |
| 4.3.3 | 2025-05-27 | Fixed contract creation and updated translations. | [Pledger.io Setup 4.3.3.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.3.3.exe) |
| 4.3.2 | 2025-04-25 | Resolve issues with rule groups and removing classifications from transactions. | [Pledger.io Setup 4.3.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.3.2.exe) |
| 4.3.1 | 2025-04-20 | Added various LLM options | [Pledger.io Setup 4.3.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.3.1.exe) |
| 4.1.3 | 2025-03-17 | Updated pagination. | [Pledger.io Setup 4.1.3.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.1.3.exe) |
| 4.1.2 | 2025-03-16 | Added missing translations. | [Pledger.io Setup 4.1.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.1.2.exe) |
| 4.1.1 | 2025-02-23 | Fixed a packaging issue that left out the user interface. | [Pledger.io Setup 4.1.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.1.1.exe) |
| 4.1.0 | 2025-02-23 | Fixed the transfer list. | [Pledger.io Setup 4.1.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.1.0.exe) |
| 4.0.2 | 2025-02-21 | Updated the API to version 4.0.2. | [Pledger.io Setup 4.0.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.0.2.exe) |
| 4.0.1 | 2025-02-21 | Fixed migrations for new MySQL and MariaDB installations. | [Pledger.io Setup 4.0.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.0.1.exe) |
| 4.0.0 | 2025-02-20 | Switched the user interface build to Vite. | [Pledger.io Setup 4.0.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%204.0.0.exe) |
| 3.8.0 | 2025-01-03 | Various UI optimizations. | [Pledger.io Setup 3.8.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.8.0.exe) |
| 3.7.1 | 2024-11-29 | Fixed an issue that hid transactions. | [Pledger.io Setup 3.7.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.7.1.exe) |
| 3.7.0 | 2024-11-10 | Add auto-suggestion for budget, contract and category when creating transactions. | [Pledger.io Setup 3.7.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.7.0.exe) |
| 3.6.0 | 2024-09-13 | Add light theme to the application. | [Pledger.io Setup 3.6.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.6.0.exe) |
| 3.5.4 | 2024-08-16 | Updated the user interface to version 1.4.3. | [Pledger.io Setup 3.5.4.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.5.4.exe) |
| 3.5.3 | 2024-08-14 | Fixed ID generation in the transaction form. | [Pledger.io Setup 3.5.3.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.5.3.exe) |
| 3.5.2 | 2024-08-09 | Various styling and minor structure updates to the UX | [Pledger.io Setup 3.5.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.5.2.exe) |
| 3.5.1 | 2024-06-20 | Fix localization issues | [Pledger.io Setup 3.5.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.5.1.exe) |
| 3.5.0 | 2024-06-17 | Minor updates to layout in the UI | [Pledger.io Setup 3.5.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.5.0.exe) |
| 3.4.1 | 2024-05-23 | Add 2-factor authentication | [Pledger.io Setup 3.4.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.4.1.exe) |
| 3.3.0 | 2024-03-29 | Add support for modifying budgets properly | Unavailable |
| 3.2.0 | 2024-03-01 | Add the importer pages | [Pledger.io Setup 3.2.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.2.0.exe) |
| 3.1.0 | 2024-02-06 | Addition of account reconciliation | [Pledger.io Setup 3.1.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.1.0.exe) |
| 3.0.2 | 2024-01-23 | Bugfix release for reporting | [Pledger.io Setup 3.0.2.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.0.2.exe) |
| 3.0.1 | 2024-01-18 | Bugfix release | [Pledger.io Setup 3.0.1.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.0.1.exe) |
| 3.0.0 | 2024-01-18 | Major front-end update | [Pledger.io Setup 3.0.0.exe](https://pledgerinstallers.z6.web.core.windows.net/Pledger.io%20Setup%203.0.0.exe) |
| 2.2.0 | 2021-02-26 | Phase out chart / time libraries in front-end | Unavailable |
| 2.1.0 | 2020-12-07 | Added icons to accounts, add overview of active sessions for the current account | Unavailable |
| 2.0.0 | 2020-11-12 | Initial release of the standalone application | Unavailable |

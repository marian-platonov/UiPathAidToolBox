# UiPath AidToolBox

A Windows desktop application that brings together tools for working with UiPath packages and libraries, and for troubleshooting machines, logs and connectivity.

**[Download the latest version](https://github.com/marian-platonov/UiPathAidToolBox/releases/latest)** · **[All releases and release notes](https://github.com/marian-platonov/UiPathAidToolBox/releases)**

## What's inside

| Area | Examples |
|---|---|
| **Packages** | Upload Processes and Test Automation projects to tenant, folder or personal workspace feeds |
| **Libraries** | Upload, check and install libraries, including restore based on `project.json` |
| **Logs and errors** | Robot log analyzer, Windows Event Log viewer, NuGet, Windows and AADSTS error lookup |
| **Troubleshooting** | Crash and hang dumps, Services Manager, Schannel + CAPI2 capture, hostname and proxy checks |
| **Utilities** | JSON editor, text comparison, PDF tools, screen recorder, GUID generator |

## Prerequisites

- 64-bit Windows.
- A screen resolution of at least 1366 x 768.
- A file archiver to extract the zip file ([7-Zip](https://www.7-zip.org/) is recommended).
- Some features require running the tool as Administrator. The tool shows an error message when this is needed.
- Library, process and folder path names should use Latin characters and Arabic numerals.
- If some features show nothing, set the Windows Regional format and Language to English, then restart.

## Getting started

1. Download `UiPathAidToolBox_vX_X_X.zip` from the [latest release](https://github.com/marian-platonov/UiPathAidToolBox/releases/latest).
2. Extract it to a folder of your choice.
3. Run `UiPathAidToolBox.exe`.
4. On first launch, read and accept the License Agreement.

The full documentation opens from **Help → Help** inside the application.

## Check for updates

Use **Help → Check for Updates** (or `Ctrl+Alt+U`). The application reads `releases.json` from the latest release and, if a newer version exists, lets you download its zip file to your `Downloads` folder. No account or credentials are needed.

Allow these hosts on TCP port 443:

- `github.com`
- `release-assets.githubusercontent.com` (GitHub redirects file downloads here)

## Reporting a problem

[Open an issue](https://github.com/marian-platonov/UiPathAidToolBox/issues) with the application version, your Windows version, the steps to reproduce and the error message.

This is a public page: remove passwords, client secrets, tokens, organization and tenant names, internal URLs and customer data before posting.

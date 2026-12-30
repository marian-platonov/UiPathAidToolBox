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

## Tool structure

```mermaid
flowchart TD
    app["UiPath AidToolBox"]
    app --> packages["<b>Packages</b><br/>Upload packages"]
    app --> libraries["<b>Libraries</b><br/>Install, upload and check"]
    app ---> misc["<b>Miscellaneous</b>"]
    app --> help["<b>Help menu</b><br/>Local documentation<br/>Check for updates<br/>About"]

    misc --> m1["<b>Main tabs</b><br/>Check system, Check network<br/>Services Manager, Error Lookup<br/>Extract logs"]
    misc --> t["<b>More applications: troubleshooting</b><br/>Dumps and process tools<br/>File lock and signature checks<br/>Event and installer logs<br/>TLS, SMTP, RDP, group policy"]
    misc --> u["<b>More applications: UiPath tools</b><br/>Robot and workflow log analyzers<br/>Configurators and generators<br/>XAML, JSON and XML utilities<br/>Audit logs, profiling, message size"]
    misc --> g["<b>More applications: utilities</b><br/>Text, JSON, JWT and regex<br/>PDF, image and QR tools<br/>Passwords and GUIDs<br/>Screen recorder, disk and file search"]
```

The groups under **More applications** are arranged here by purpose. [SCREENSHOTS.md](SCREENSHOTS.md) shows each tool.

## Screenshots

See [screenshots of all 61 tools](SCREENSHOTS.md).

Select an image to see it full size.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="screenshots/home.png"><img src="screenshots/home.png" alt="Home screen"></a><br><sub>Home: Packages, Libraries and Miscellaneous</sub></td>
<td align="center" valign="top" width="50%"><a href="screenshots/upload-libraries.png"><img src="screenshots/upload-libraries.png" alt="Upload libraries page"></a><br><sub>Upload libraries with a choice of authentication</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="screenshots/check-network.png"><img src="screenshots/check-network.png" alt="Check network page"></a><br><sub>Network, proxy and certificate checks</sub></td>
<td align="center" valign="top" width="50%"><a href="screenshots/event-log-viewer.png"><img src="screenshots/event-log-viewer.png" alt="Windows Event Log Viewer"></a><br><sub>Windows Event Log Viewer with filtering and export</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="screenshots/profiling-viewer.png"><img src="screenshots/profiling-viewer.png" alt="UiPath Profiling Viewer"></a><br><sub>Profiling Viewer for Studio execution files</sub></td>
<td align="center" valign="top" width="50%"><a href="screenshots/pdf-tool-hub.png"><img src="screenshots/pdf-tool-hub.png" alt="PDF Tool Hub"></a><br><sub>PDF Tool Hub, running locally in the browser</sub></td>
</tr>
</table>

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

## Documentation

The documentation is included in the download and opens in your web browser. You can open it in either of these ways:

- In the application, select **Help → Help** (or press `Ctrl+Alt+I`).
- In the folder where you extracted the zip file, open `documentation\home.html`.

```text
UiPathAidToolBox_vX_X_X\
├── UiPathAidToolBox.exe     the application
├── documentation\
│   └── home.html            start page of the documentation
├── scripts\                 scripts used by the tools
├── tools\                   bundled third-party utilities
└── images\                  icons and pictures used by the application
```

## Check for updates

Use **Help → Check for Updates** (or `Ctrl+Alt+U`). The application reads `releases.json` from the latest release and, if a newer version exists, lets you download its zip file to your `Downloads` folder. No account or credentials are needed.

Allow these hosts on TCP port 443:

- `github.com`
- `release-assets.githubusercontent.com` (GitHub redirects file downloads here)

## Reporting a problem

[Open an issue](https://github.com/marian-platonov/UiPathAidToolBox/issues) with the application version, your Windows version, the steps to reproduce and the error message.

This is a public page: remove passwords, client secrets, tokens, organization and tenant names, internal URLs and customer data before posting.

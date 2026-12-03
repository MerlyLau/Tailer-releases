# Tailer

Official website [https://tailer.tech/](https://tailer.tech/) · [GitHub Releases](https://github.com/MerlyLau/Tailer-releases/releases)

**Current version 0.3.2**

## Download

| Platform | Requirements | Download |
| --- | --- | --- |
| Windows | Recommended installer (x64) | [Tailer_0.3.2_x64-setup.exe](https://tailer.tech/releases/Tailer_0.3.2_x64-setup.exe) |
| Ubuntu (.deb) | Ubuntu 22.04 and newer (amd64) | [Tailer_0.3.2_amd64.deb](https://tailer.tech/releases/Tailer_0.3.2_amd64.deb) |
| Ubuntu Snap | Ubuntu 20.04 and newer (amd64) | [Tailer_0.3.2_amd64.snap](https://tailer.tech/releases/Tailer_0.3.2_amd64.snap) |

## Installation

On Windows, open the installer. On Ubuntu, run the command for the package you downloaded.

### Ubuntu (.deb)

```bash
sudo apt install ./Tailer_0.3.2_amd64.deb
```

To uninstall the deb package:

```bash
sudo apt remove tailer
```

### Ubuntu Snap

```bash
sudo snap install --dangerous ./Tailer_0.3.2_amd64.snap
```

Run the same command to update a local Tailer Snap. If you have the earlier Snap, Tailer installs separately and the earlier app keeps its settings.

To uninstall the Snap package:

```bash
sudo snap remove tailer
```

## Overview

TAILER is a desktop tool for Windows and Ubuntu that supports log investigation for development, operations, and technical support teams, as well as everyday text viewing, editing, and analysis. It brings familiar editing controls, search, and comparison into one workspace, so you can follow a clue across logs and jump back to the source.

Start with local logs or a Jira issue. The AI Agent can investigate using the issue description and attached logs, then point you to the source lines so you can verify the findings and decide what to check next. Reuse saved search templates when similar issues come up.

## Features

### Investigate logs with the AI Agent

Start with logs or search results, surface clues worth following, and review the source lines.

### Investigate from a Jira issue

Find issues, retrieve relevant log attachments, and let the AI Agent use the issue description and logs to surface evidence you can verify.

### Reuse common searches

Save keywords and regular expressions as templates for recurring investigations.

### Build a timeline across logs

Merge logs by timestamp, follow events in order, and jump back to the source file.

### Find anomalies across files

Search open logs, narrow results by time, severity, or request ID, and jump straight to a matching line.

### Compare two files side by side

See highlighted differences and quickly find what changed between two text or log files.


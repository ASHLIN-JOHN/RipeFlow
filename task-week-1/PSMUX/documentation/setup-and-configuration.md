# PSMUX – Setup and Configuration

## 1. Introduction

This document explains the setup and configuration of PSMUX on Windows and how it was used to create a multi-pane development workspace with WSL, OpenCode and Antigravity CLI.

## 2. Prerequisites

The following tools were used in the development environment:

- Windows 11
- Windows PowerShell 7
- PSMUX
- Windows Subsystem for Linux (WSL)
- Ubuntu
- OpenCode CLI
- Antigravity CLI

## 3. PowerShell Setup

PowerShell was used as the initial command-line environment for managing PSMUX.

### Step 1: Open PowerShell

Open Windows Terminal or PowerShell.

### Step 2: Verify PowerShell Version

Execute:

```powershell
$PSVersionTable
```

This displays the installed PowerShell version and environment information.

## 4. WSL Setup

Windows Subsystem for Linux (WSL) provides a Linux environment directly within Windows.

### Step 1: Verify WSL Installation

```powershell
wsl --version
```

### Step 2: Open the Linux Environment

```powershell
wsl
```

This launches the configured Linux distribution.

### Step 3: Verify Linux Environment

Execute:

```bash
pwd
ls
python3 --version
```

These commands help verify the current working directory, inspect files and check the installed Python version.

## 5. PSMUX Workspace Configuration

PSMUX was used to create a workspace with multiple terminal panes.

### Step 1: Launch PSMUX

Open PowerShell and launch your PSMUX workspace.

### Step 2: Create a Horizontal Split

Execute:

```powershell
psmux split-window -h
```

This creates an additional pane by splitting the current terminal horizontally.

### Step 3: Organize the Development Environment

Configure the available panes for different activities:

- Linux terminal using WSL.
- OpenCode CLI.
- Antigravity CLI.

Each pane provides an independent terminal working area.

## 6. Running the Development Environment

### Pane 1: Linux Environment

Open WSL and navigate to the GitHub MCP Agent project directory.

Example commands:

```bash
wsl
cd /mnt/c/github-mcp-agent
pwd
ls
python3 --version
```

The project environment was inspected to identify its backend, test files and Python environment.

### Pane 2: OpenCode

Launch OpenCode CLI in its designated terminal pane.

This environment is used to interact with the AI coding agent and perform development-related tasks.

### Pane 3: Antigravity CLI

Launch Antigravity CLI in its designated terminal pane.

This provides another AI development environment within the same PSMUX workspace.

## 7. Final Workspace

After configuration, the terminal workspace contains:

| Pane | Environment | Purpose |
|---|---|---|
| Pane 1 | WSL / Ubuntu | Linux commands and project environment |
| Pane 2 | OpenCode | AI-assisted development |
| Pane 3 | Antigravity CLI | AI-assisted development |

## 8. Verification

The workspace configuration was verified by checking:

- Multiple terminal panes were available.
- WSL successfully opened the Linux environment.
- Project files and directories were accessible.
- Python runtime information was displayed.
- OpenCode and Antigravity CLI were available in separate panes.

## 9. Conclusion

The setup demonstrates how PSMUX can be used to organize a Windows-based development environment with Linux support and multiple AI development tools.

This configuration provides a centralized terminal workspace for managing different development activities without requiring multiple independent terminal windows.

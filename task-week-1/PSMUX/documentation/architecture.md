# PSMUX – System Architecture

## 1. Introduction

PSMUX is used to organize multiple terminal sessions within a single terminal workspace. It allows developers to divide the terminal into multiple panes and work with different command-line environments and development tools simultaneously.

In this exploration, PSMUX was used to create a multi-pane workspace combining Windows PowerShell, WSL (Linux), OpenCode and Antigravity CLI.

## 2. Technologies and Their Responsibilities

| Technology | Responsibility |
|---|---|
| PSMUX | Creates and manages multiple terminal panes. |
| Windows PowerShell | Provides the initial Windows command-line environment. |
| WSL | Provides access to a Linux environment from Windows. |
| Ubuntu | Provides the Linux shell for executing commands. |
| OpenCode | Runs an AI coding agent inside a terminal pane. |
| Antigravity CLI | Provides another AI development environment inside a terminal pane. |

## 3. Overall Workspace Architecture

The workspace is divided into three main working areas.

```text
                 WINDOWS TERMINAL
                        |
                        v
                      PSMUX
                        |
              Multi-Pane Workspace
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      PANE 1         PANE 2         PANE 3
          |             |             |
          v             v             v
         WSL         OpenCode     Antigravity
          |             |             |
          v             v             v
      Linux Shell    AI Agent     AI Agent
          |
          v
    Project Directory
          |
     +----+-----+
     |          |
   Backend    Tests
```

*Note: This represents the practical workspace arrangement, not the internal source-code architecture of PSMUX.*

## 4. Pane-Level Architecture

### Pane 1 – Linux Development Environment

**Technologies:** WSL, Ubuntu, Python.

Responsibilities:

- Access the Linux environment from Windows.
- Navigate through project directories.
- Inspect project files and folders.
- Verify the Python runtime.
- Work with backend development environments.

Commands executed:

```bash
wsl
ls
pwd
python3 --version
```

Observed working directory:

```text
/mnt/c/github-mcp-agent
```

Observed Python version:

```text
Python 3.14.4

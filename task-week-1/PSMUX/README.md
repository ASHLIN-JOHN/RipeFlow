# PSMUX – Terminal Multiplexer and Multi-Agent Development Environment

## 1. Overview

PSMUX is a terminal multiplexer that allows users to organize and manage multiple terminal sessions within a single terminal window.

During my Ripeflow internship, I explored PSMUX to create a multi-pane development environment where I could work with Linux commands, OpenCode and Antigravity CLI simultaneously.

## 2. Objectives

- Understand terminal multiplexing and pane management.
- Explore horizontal window splitting.
- Integrate a Linux development environment using WSL.
- Run multiple AI development tools in a single workspace.
- Improve productivity by managing multiple terminal sessions simultaneously.

## 3. Technologies Explored

| Technology | Purpose |
|---|---|
| PSMUX | Terminal pane and session management |
| Windows PowerShell | Windows command-line environment |
| WSL | Linux environment on Windows |
| Ubuntu | Linux shell environment |
| OpenCode | AI coding agent |
| Antigravity CLI | AI development agent |
| Python | Backend project runtime |

## 4. Practical Implementation

### Multi-Pane Terminal Workspace

Created a split-terminal workspace using PSMUX.

The workspace included:

- Linux terminal through WSL.
- OpenCode AI coding agent.
- Antigravity CLI.

This allowed multiple development environments and AI tools to be accessed from one terminal window.

### Commands Executed

```powershell
psmux split-window -h
```

```powershell
wsl
```

```bash
ls
pwd
python3 --version
```

### Project Environment

The Linux terminal was opened inside the GitHub MCP Agent project directory.

The project environment contained:

- backend/
- tests/
- requirements.txt
- venv/

Python runtime was verified using:

```bash
python3 --version
```

The displayed Python version was `3.14.4`.

## 5. Workspace Architecture

```text
             PSMUX
               |
       Multi-Pane Workspace
               |
       +-------+--------+
       |       |        |
       v       v        v
      WSL   OpenCode  Antigravity
       |       |        |
       v       v        v
     Linux   AI Agent  AI Agent
     Shell
```

## 6. Key Learnings

- Understanding terminal multiplexing.
- Creating multiple terminal panes.
- Using WSL for Linux-based development.
- Managing AI development tools within a shared workspace.
- Running and inspecting a Python project environment through Linux.

## 7. Conclusion

This exploration demonstrated how PSMUX can be used to organize multiple terminal environments within a single workspace. By combining WSL, OpenCode and Antigravity CLI, I explored a more organized workflow for AI-assisted development.

---

**Internship:** Ripeflow  
**Task:** Week 1 – PSMUX Exploration

# PSMUX Commands Reference

This document contains the PSMUX and terminal commands used while setting up and working with the multi-pane terminal workspace.

## 1. PSMUX Commands

### Split the Terminal Horizontally

```bash
psmux split-window -h
```

**Purpose:** Splits the current terminal window horizontally to create another pane.

**Usage:** Used to organize multiple working environments inside one terminal workspace.

### List Panes in a Session

```bash
psmux list-panes -t internship
```

**Purpose:** Displays the panes available in the `internship` session.

**Usage:** Used to check the panes created in the workspace.

## 2. WSL Commands

### Enter WSL

```powershell
wsl
```

**Purpose:** Opens the configured Linux environment from Windows PowerShell.

**Usage:** Used to access the Ubuntu/Linux terminal inside the PSMUX workspace.

## 3. Linux Terminal Commands

### List Files and Directories

```bash
ls
```

**Purpose:** Displays files and folders in the current directory.

### Print Working Directory

```bash
pwd
```

**Purpose:** Displays the full path of the current working directory.

### Check Python Version

```bash
python3 --version
```

**Purpose:** Displays the installed Python 3 version.

**Observed output:**

```text
Python 3.14.4
```

## 4. Commands Used in the Workspace

| Command | Purpose |
|---|---|
| `psmux split-window -h` | Creates a horizontal terminal split |
| `psmux list-panes -t internship` | Lists panes in the internship session |
| `wsl` | Opens the Linux environment |
| `ls` | Lists files and directories |
| `pwd` | Shows the current directory |
| `python3 --version` | Checks the Python version |

## 5. Practical Usage Flow

```text
Start PSMUX Workspace
        |
        v
Create Terminal Panes
        |
        v
Open WSL in Linux Pane
        |
        v
Navigate to Project Directory
        |
        v
Check Files and Python Version
        |
        v
Use Separate Panes for
Different Development Tools
```

## 6. Key Learning

- Learned to split a terminal into multiple panes using PSMUX.
- Practised checking and managing panes in a session.
- Used WSL to access a Linux environment from Windows.
- Practised basic Linux navigation and environment-verification commands.
- Understood how multiple development tools can be organized in one terminal workspace.

---

*Note: This reference includes the commands used during the demonstrated workspace setup. Exact OpenCode and Antigravity CLI launch commands are not included because they have not been documented here.*

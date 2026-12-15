# DeskVNC – System Architecture

## 1. Introduction

DeskVNC is a remote desktop application designed to provide remote access and control across different devices. It supports multiple remote access protocols and provides additional capabilities through MCP-based AI agent integration.

Its architecture can be understood through the following major components.

## 2. Overall Application Architecture

### 2.1 Architecture Components

| Component | Responsibility |
|---|---|
| Frontend / User Interface | Provides the interface for managing connections and accessing remote desktops. |
| Connection Management | Handles remote host configuration and connection lifecycle. |
| Protocol Layer | Supports communication through VNC, RDP and SSH. |
| Remote Desktop Client | Establishes and manages remote desktop sessions. |
| Backend Services | Handles application-level operations and supporting functionality. |
| MCP Integration | Exposes supported application capabilities to MCP-compatible AI agents. |
| AI Agent Integration | Allows an external AI agent to interact with supported tools through MCP. |

### 2.2 Overall Architecture Flow

```text
              USER
                |
                v
       DESKVNC APPLICATION
                |
       +--------+---------+
       |                  |
       v                  v
 Connection          User Interface
 Management               |
       |                  |
       +--------+---------+
                |
                v
         Protocol Layer
                |
        +-------+-------+
        |       |       |
        v       v       v
       VNC     RDP     SSH
        |
        v
   REMOTE MACHINE

                |
                v
          MCP INTEGRATION
                |
                v
          AI AGENT CLIENT
```

Note: This is a conceptual architecture illustrating the major functional areas, not an implementation-level source-code architecture.

## 3. Remote Desktop Connection Architecture

### 3.1 Technologies

- DeskVNC – Remote desktop client.
- TightVNC – VNC server running on the remote machine.
- VNC Protocol – Communication protocol used for remote desktop access.

### 3.2 Architecture Flow

```text
+---------------------------+
|      LOCAL MACHINE        |
|                           |
|         DeskVNC           |
|             |             |
|     Host Configuration    |
+-------------|-------------+
              |
              | IP Address
              | VNC Connection
              |
              v
+---------------------------+
|      REMOTE MACHINE       |
|                           |
|       TightVNC Server     |
|             |             |
|      VNC Authentication   |
|             |             |
|      Remote Desktop       |
+---------------------------+
```

### 3.3 Connection Workflow

1. TightVNC is installed on the remote machine.
2. A VNC password is configured.
3. The TightVNC server is started.
4. The remote machine's IP address is obtained.
5. The IP address is entered in DeskVNC.
6. DeskVNC initiates the VNC connection.
7. Authentication is performed.
8. The remote desktop session is established.

## 4. MCP and OpenCode Integration Architecture

### 4.1 Technologies

- DeskVNC – Remote desktop application.
- MCP – Model Context Protocol for connecting AI agents with external tools.
- OpenCode – AI agent client.
- Microsoft Edge – Browser used for the automation task.
- Gmail – Email service used in the demonstration.

### 4.2 Architecture Flow

```text
+---------------------------+
|         USER              |
|                           |
| Natural Language Prompt   |
+-------------|-------------+
              |
              v
+---------------------------+
|         OpenCode          |
|                           |
|       AI Agent            |
+-------------|-------------+
              |
              v
+---------------------------+
|        MCP Client         |
|                           |
|    DeskVNC MCP Server     |
+-------------|-------------+
              |
              v
+---------------------------+
|       DeskVNC             |
|                           |
| Remote Device Interaction |
+-------------|-------------+
              |
              v
+---------------------------+
|     REMOTE MACHINE        |
|                           |
|     Microsoft Edge        |
|             |             |
|             v             |
|          Gmail            |
|             |             |
|             v             |
|      Email Sent           |
+---------------------------+
```

### 4.3 Execution Workflow

1. DeskVNC MCP is configured and connected with OpenCode.
2. The user provides a natural-language instruction.
3. OpenCode processes the requested task.
4. OpenCode interacts with the configured DeskVNC MCP tools.
5. The remote machine is accessed through DeskVNC.
6. Microsoft Edge is opened on the remote machine.
7. Gmail is accessed.
8. An internship enquiry email is composed and sent.

**Demonstration Result:** Successfully performed email composition and sending through an AI-agent-driven remote desktop workflow.

## 5. Architecture Summary

The DeskVNC exploration demonstrates two different capabilities:

| Architecture | Main Purpose | Outcome |
|---|---|---|
| TightVNC + DeskVNC | Remote desktop connectivity | Successfully connected to a remote machine. |
| DeskVNC MCP + OpenCode | AI-agent-based remote interaction | Successfully automated an email-sending task. |

## 6. Conclusion

DeskVNC combines remote desktop access with extensibility through MCP integration. Its remote connectivity capabilities allow users to access remote machines, while MCP integration enables compatible AI agents to interact with supported remote desktop functionality.

The practical demonstrations explored both traditional remote desktop connectivity and AI-agent-driven remote interaction.

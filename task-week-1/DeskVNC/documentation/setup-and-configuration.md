# DeskVNC – Setup and Configuration Guide

## 1. Prerequisites

Before establishing a remote desktop connection, ensure the following:

- DeskVNC is installed on the local machine.
- TightVNC is installed on the remote machine.
- Both machines are powered on and connected to the network.
- The remote machine's IP address is available.
- VNC authentication password is configured.
- Required firewall permissions are available.

## 2. TightVNC Server Setup

TightVNC acts as the VNC server on the remote machine and allows a compatible VNC client to access its desktop.

### Step 1: Install TightVNC

1. Download and install TightVNC on the remote machine.
2. Complete the installation process.
3. Select the required server components during installation.

### Step 2: Configure Authentication Password

1. Open TightVNC Server configuration.
2. Locate the password or authentication settings.
3. Set a VNC access password.
4. Save the configuration.

The password is used to authenticate incoming VNC connections.

### Step 3: Start the VNC Server

1. Start the TightVNC Server service or server application.
2. Ensure the server is running.
3. Check the machine's network connectivity.

### Step 4: Obtain the Remote Machine IP Address

Open Command Prompt on the remote machine and execute:

```powershell
ipconfig
```

Locate the active network adapter and identify its IPv4 address.

Example:

```text
IPv4 Address: 192.168.1.105
```

The above address is only an example. Use the actual remote machine IP address.

## 3. DeskVNC Host Configuration

After setting up TightVNC, configure the remote machine in DeskVNC.

### Step 1: Open DeskVNC

Launch the DeskVNC application on the local machine.

### Step 2: Add a New Host / Device

1. Navigate to the host or device management section.
2. Select the option to add a new host/device.
3. Enter a recognizable device name.
4. Enter the remote machine's IP address.
5. Configure the required VNC connection details.

### Step 3: Connect to the Remote Machine

1. Select the newly added remote device.
2. Click the Connect option.
3. Enter the configured VNC authentication password when prompted.
4. Complete authentication.

### Step 4: Verify the Connection

After successful authentication, the remote desktop window opens.

You can now view and interact with the connected remote machine.

**Expected Result:** The remote desktop is successfully accessible through DeskVNC.

## 4. Connecting Machines on Different Wi-Fi Networks

When the local and remote machines are connected to different Wi-Fi networks, direct connections using a private IP address may not work.

### Scenario 1: Both Machines on the Same Wi-Fi Network

- Obtain the remote machine's local IPv4 address.
- Add the IP address in DeskVNC.
- Ensure the VNC server is running.
- Establish the connection.

### Scenario 2: Machines on Different Wi-Fi Networks

When connecting across different networks, additional network configuration or a secure remote-access method may be necessary.

Possible approaches include:

1. **VPN:** Connect both machines through an authorized VPN so they can communicate securely.
2. **Approved Remote-Access Network:** Use an organization-approved remote-access solution.
3. **Network Administration Assistance:** Contact the network administrator or authorized technical support team for assistance with connectivity.

If assistance from another person is required, obtain their permission and ask them to provide or configure the necessary authorized network access.

**Important:** Do not ask someone to share their Wi-Fi password, personal credentials or account passwords. Use authorized network access instead.

Do not expose the VNC server directly to the public internet or forward its port without an approved, secured configuration.

## 5. DeskVNC MCP Configuration with OpenCode

After establishing the remote desktop connection, configure DeskVNC MCP integration with OpenCode.

### Step 1: Configure DeskVNC MCP

1. Ensure DeskVNC MCP is configured.
2. Add the DeskVNC MCP server to the OpenCode configuration.
3. Verify that the MCP server is recognized.

### Step 2: Verify MCP Connection

Open PowerShell and execute:

```powershell
opencode mcp list
```

Verify that DeskVNC appears with a connected status.

### Step 3: Execute a Natural-Language Instruction

Open OpenCode and provide an instruction describing the required remote task.

Example:

```text
Open Microsoft Edge on the remote device connected through DeskVNC.
Navigate to Gmail.
Compose an internship enquiry email to the specified recipient.
Enter the subject and email content.
Review the email and send it.
```

### Step 4: Verify Execution

1. Observe the remote machine's browser activity.
2. Verify that Microsoft Edge opens.
3. Check that Gmail is accessed.
4. Verify that the email is composed correctly.
5. Confirm successful sending.

**Expected Result:** OpenCode successfully performs the requested browser-based email automation using DeskVNC MCP.

## 6. Troubleshooting

| Issue | Possible Solution |
|---|---|
| Remote machine not detected | Verify the IP address and network connectivity. |
| Connection refused | Ensure TightVNC Server is running and the firewall allows authorized connections. |
| Authentication failed | Verify the configured VNC password. |
| Different Wi-Fi networks | Use an approved VPN or remote-access solution. |
| MCP not connected | Verify OpenCode MCP configuration and server availability. |
| Browser automation fails | Check remote desktop connectivity and the available MCP tools. |

## 7. Security Considerations

- Use strong VNC authentication passwords.
- Never publish passwords or private credentials in GitHub.
- Use authorized remote-access connections.
- Avoid exposing VNC services directly to the public internet.
- Protect email accounts and sensitive information during automation.
- Verify email content and recipient before sending.

## 8. Conclusion

This setup demonstrates the complete workflow of configuring TightVNC, establishing a remote desktop connection through DeskVNC, and integrating DeskVNC MCP with OpenCode.

The practical implementation successfully demonstrated remote desktop access and AI-agent-driven browser automation.

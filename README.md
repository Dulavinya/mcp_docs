# MCP Server Support in WSO2 Integrator: MI

The MI VS Code extension now supports the **Model Context Protocol (MCP)**, allowing you to expose your existing REST APIs and mediation sequences as standardized, AI-accessible tools. This means any MCP-compatible AI agent can discover and invoke your integration logic through natural language — without modifying your existing APIs or sequences.

---

## Overview

With MCP Server support, you can:

- Expose REST API operations as MCP tools in a few clicks.
- Convert existing mediation sequences into callable AI tools.
- Create new tool sequences directly from the MCP Server wizard.
- Manage all configured tools from a single consolidated view in the VS Code side panel.

---

## Prerequisites

Before you begin, ensure the following:

- WSO2 MI VS Code Extension is installed and up to date.
- You have an existing MI project open in VS Code.
- (Optional) You have REST APIs or sequences already defined in the project.

---

## Step 1 - Open the Artifact Creation Panel

In the VS Code **Project Explorer** side panel, click **Add Artifact**.

<!-- SCREENSHOT: VS Code Project Explorer with "Add Artifact" button highlighted -->
![Add Artifact](screenshots/apis.png)

This opens the artifact creation panel listing the available artifact types.

---

## Step 2 - Select MCP Server

From the artifact creation panel, select **MCP Server**.

<!-- SCREENSHOT: Artifact creation panel with "MCP Server" option highlighted -->
![Select MCP Server](screenshots/mcp_create.png)

This launches the **MCP Server creation wizard** directly inside the extension.

---

## Step 3 - Configure the MCP Server

In the wizard, provide the following details:

| Field       | Description                                      |
|-------------|--------------------------------------------------|
| **Name**    | A unique name for your MCP server (e.g., `order-server`). |
| **Port**    | The port number the MCP server will listen on.   |

Once you have filled in the details, click **Create**.

<!-- SCREENSHOT: MCP Server creation wizard with Name and Port fields filled in -->
![MCP Server Wizard](screenshots/name_mcp.png)

MI automatically generates the required **inbound endpoint** and **configuration artifacts** and places them into your project structure.

### Advanced Options: CORS Headers

The MCP Server wizard includes **Advanced Options** where you can configure **CORS (Cross-Origin Resource Sharing)** headers. This is important if your MCP server will be accessed from different domains or by web-based AI agents.

You can edit the following CORS settings:

| Setting | Description | Default |
|---------|-------------|---------|
| **CORS Allow Origin** | Specifies which domains can access your MCP server. Use `*` to allow all origins. | `*` |
| **CORS Allow Methods** | HTTP methods permitted for CORS requests (e.g., GET, POST, OPTIONS). | `GET, POST, OPTIONS` |
| **CORS Allow Headers** | Custom headers that clients can send (e.g., `Content-Type`, `Mcp-Session-Id`). | `Content-Type, Mcp-Session-Id` |
| **CORS Expose Headers** | Headers that the browser can expose to clients (e.g., `Mcp-Session-Id`). | `Mcp-Session-Id` |
| **Keep-Alive Interval (ms)** | Time interval for keep-alive messages to maintain the connection. | `30000` |

You can modify these values directly in the wizard before creating the MCP server, allowing you to customize cross-origin access policies according to your security requirements.

!!! note
    Your new MCP server will appear in the **Project Explorer** side panel under your project, listed alongside your other artifacts. You can select it at any time to open its configuration view.

<!-- SCREENSHOT: Project Explorer showing the new MCP server listed under the project -->
![MCP Server in Project Explorer](screenshots/created_mcp.png)

---

## Step 4 - Add Tools

MCP tools define what operations the AI agent can invoke. You can add tools from existing REST APIs, from existing mediation sequences, or by creating a new sequence tool from scratch.

### Option A: Add Tools from a REST API

1. Click **Add Tool** and select **From APIs**.

    <!-- SCREENSHOT: "Add Tool" dropdown with "From APIs" option highlighted -->
    ![Add Tool From APIs](screenshots/select_fromapis.png)

2. Choose the target API from the dropdown (e.g., `Orders API`). MI reads your project and lists all available operations automatically.

    <!-- SCREENSHOT: API dropdown with Operations list displayed -->
    ![Select API and Operations](screenshots/operationlist.png)

3. Select the operations you want to expose as tools (e.g., `POST /orders` and `GET /orders/{id}`).

4. Optionally, provide a custom **name** and **description** for each tool, or click **Fill with AI** to auto-generate them.

    <!-- SCREENSHOT: Tool name and description fields with "Fill with AI" button -->
    ![Fill with AI](screenshots/api_filled.png)

    !!! info
        MI extracts input schemas directly from your existing REST API definitions — no manual schema configuration is needed.

5. Click **Add** to save the tools to your MCP server.

---

### Option B: Add Tools from a Mediation Sequence

1. Click **Add Tool** and select **From Sequences**.

    <!-- SCREENSHOT: "Add Tool" dropdown with "From Sequences" option highlighted -->
    ![Add Tool From Sequences](screenshots/select_seqs.png)

2. Select the target sequence from the list.

3. Provide a **description** for the tool.

4. Define the **input schema**. MI supports a shorthand JSON syntax — for example, typing:

    ```json
    {"orderId": "string"}
    ```

    is automatically expanded into a complete, standards-compliant JSON Schema.

    <!-- SCREENSHOT: Input schema field showing shorthand syntax and the expanded JSON Schema preview -->
    ![Input Schema Shorthand](screenshots/seq_filled.png)

5. Click **Add** to save.

---

### Option C: Create a New Tool

If the logic you need doesn't yet exist as a sequence, you can create it inline:

1. Click **Add Tool** and select **New Tool**.

    <!-- SCREENSHOT: "Add Tool" dropdown with "New Tool" option highlighted -->
    ![New Tool Option](screenshots/new_tool_select.png)

2. Provide a **name**, **description**, and **input schema** for the new tool.

    <!-- SCREENSHOT: New Tool creation form with name, description, and schema fields -->
    ![New Tool Form](screenshots/new_tool.png)

3. Click **Create**. MI generates the sequence artifact and immediately opens the **Sequence Editor** for you to implement the logic.

---

## Step 5 - Review and Manage the MCP Server

Once tools are configured, you can review and manage everything from the **MCP Servers** section in the VS Code side panel.

Click on your MCP server entry to open a **consolidated view** showing:

- All configured tools (HTTP API tools and sequence-based tools).
- Tool names, descriptions, and input schemas.
- Options to **update** or **remove** individual tools.
- MCP server configuration settings (name, port).

<!-- SCREENSHOT: Consolidated MCP Server view showing all configured tools and management options -->
![MCP Server Consolidated View](screenshots/view.png)

---

## What's Next?

Once your MCP server is running, any MCP-compatible AI agent or client can connect to it and interact with your integration system through natural language. For example, an AI assistant connected to your `order-server` could:

- Create a new order by invoking `POST /orders`.
- Retrieve an order status by calling `GET /orders/{id}`.
- Execute custom backend logic through your mediation sequences.

No additional development overhead — your existing REST APIs and sequences become first-class citizens in AI-powered workflows.

!!! tip
    To test your MCP server locally, start your MI runtime from VS Code and connect an MCP-compatible client (such as Claude Desktop or any MCP inspector tool) to the configured port.

---


# Interactive Terminal MCP

A Model Context Protocol (MCP) server that provides **stateful, interactive terminal access**.

Unlike standard command execution tools that run in isolation, this server allows LLMs to spawn persistent processes (like `bash`, `python -i`, or `docker`), maintain session context, and interact with shells via standard input/output streams.

## Features

- **Stateful Sessions**: Environment variables, working directories, and process states persist between commands.
- **Interactive Support**: Specifically designed for REPLs and interactive CLIs that require continuous input.
- **Output Control**: Supports waiting for specific output patterns (regex) to ensure commands complete before returning.
- **Session Management**: Handle multiple concurrent terminal sessions.
- **History**: Access full session logs via MCP resources.

## Use Cases & Comparison

Standard command execution tools usually run in isolation (stateless). This MCP server allows for persistent sessions (stateful), which is critical for remote management and debugging tools.

### Scenario 1: Remote SSH Session

**Without this MCP**: The Agent cannot maintain an open SSH connection. It must reconnect for every single command, which is slow and loses shell context.
> `ssh user@host "cd /var/www"` (exits) -> `ssh user@host "ls"` (starts fresh in home dir)

**With Interactive-Terminal-MCP**: The Agent opens one connection and operates like a human user.
1. `spawn_process(["ssh", "user@192.168.1.50"])`
2. `send_command(id, "cd /var/www")`
3. `send_command(id, "ls")` -> Output: `index.php` (Context preserved)

### Scenario 2: Interactive Debugging (GDB / Radare2)

**Without this MCP**: Impossible to run effectively. Standard execution tools cannot handle interactive prompts or stepping through code.

**With Interactive-Terminal-MCP**: The Agent can drive complex interactive tools.
1. `spawn_process(["gdb", "./vulnerable_binary"])`
2. `send_command(id, "break main", wait_for="(gdb)")`
3. `send_command(id, "run", wait_for="Breakpoint 1")`

## Usage

### Running Directly

```bash
uvx interactive-terminal-mcp
```

### Integration with Claude Code

You can add this server to Claude Code `uvx`.

**Using pipx:**

```bash
claude mcp add --transport stdio interactive-terminal-mcp -- uvx interactive-terminal-mcp
```

**Manual Configuration (`claude_config.json`):**

```json
{
  "mcpServers": {
    "interactive-terminal": {
      "command": "uvx",
      "args": ["interactive-terminal-mcp"]
    }
  }
}
```

## Available Tools

### `spawn_process`
Starts a new interactive process.
- **Arguments**:
  - `command` (List[str]): The command to run (e.g., `["bash"]`, `["python3", "-i"]`).
- **Returns**: `session_id` (str)

### `send_command`
Sends input to an active session and waits for output.
- **Arguments**:
  - `session_id` (str): The target session ID.
  - `cmd` (str): The command string to send.
  - `wait_for` (str, optional): Regex pattern to wait for (e.g., `\$\s*`). Defaults to a short timeout if not provided.
  - `timeout` (int, optional): Maximum time to wait in seconds.

### `read_buffer`
Reads any pending output from the session buffer without sending new commands.
- **Arguments**: `session_id` (str)

### `kill_session`
Terminates a specific session.
- **Arguments**: `session_id` (str)

## Resources

- **`cli://{session_id}/history`**: Retrieves the full interaction history (inputs and outputs) for a specific session.

## Roadmap

- [ ] **Session Recording**: Support saving interaction logs in standard formats (e.g., [asciinema](https://asciinema.org/)) for replay and auditing.
- [ ] **Human Intervention**: Enable mechanisms for users to pause, terminate, or manually intervene in active shell sessions managed by the Agent.

---

> [!WARNING]
> **Security Warning**: This tool provides full terminal access to the connected LLM. The LLM will have the same permissions as the user running the MCP server. Use only in trusted environments or sandboxed containers (e.g., Docker) to prevent unauthorized system modifications.

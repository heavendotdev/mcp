# Heaven MCP server

[Heaven](https://heaven.dev) provides fast, reliable, and cheap sandboxes
for coding agents. Give each task a Linux VM, run tests and reconnect to
the same job after a disconnect.

## Connect a hosted client

Use `https://heaven.dev/mcp` with an OAuth client. Keep the exact URL
provided by an installed plugin, including `?purchases=0` when present.
Sign in again after the migration. Old Computer grants do not transfer.

Check the client and its return address. As a project member or owner,
choose the workspace and project. Access starts read-only, which can
include job output and files. Select **Allow changes** only if the agent
may execute commands, write files and create, stop or delete sandboxes.
Running sandboxes use [project credit](https://heaven.dev/docs/spending).

If hosted sign-in is unavailable, use a project key with the local CLI.

## Use a project key

Use the [Runtime MCP guide](https://heaven.dev/docs/mcp) to configure a
project key through your client's secret settings. Check the API host in
project settings before sending a key. Never paste it into a chat.

Start with the [CLI](https://heaven.dev/docs/cli) in read-only mode.
Set `HEAVEN_DOMAIN` and `HEAVEN_API_KEY` in the server's environment.

```json
{
  "mcpServers": {
    "heaven": { "command": "hvn", "args": ["mcp", "--read-only"] }
  }
}
```

For an HTTPS client with project-key support, use the project's API host
and `/mcp?read_only=true`. Give a status-only key to a client that only
needs to list sandboxes and check requests. A key with file or result
access can read those contents even in read-only mode.

## Try it

Ask the agent to list project sandboxes with `sandbox_list`. For changes,
enable writes and grant only the actions the agent needs.

- Create a sandbox with `sandbox_create`. Follow the ticket using
  `sandbox_status` before running a command.
- Run a command with `sandbox_exec`. If it is still pending, use the same
  sandbox and job IDs with `sandbox_result` to collect output and exit status.
- Use `sandbox_upload` and `sandbox_download` for files up to 1 MiB.
- Keep files with `sandbox_stop` and boot fresh with `sandbox_start`.
  On a standard sandbox, use `sandbox_suspend` and `sandbox_resume` to
  keep processes and memory too. Check the [save type](https://heaven.dev/docs/saves).

Use a unique operation ID for each change. If the reply is lost, retry the
same arguments with that ID. Disconnecting does not stop the sandbox.

[Agent setup](https://heaven.dev/docs/agents) · [Project permissions](https://heaven.dev/docs/keys) · [Support](mailto:support@heaven.dev)
